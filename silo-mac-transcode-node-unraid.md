---
title: "Use a Mac mini as a Silo transcode node (Silo on Unraid)"
description: "Step-by-step: run Silo Server on Unraid and offload video transcoding to an Apple Silicon Mac mini using VideoToolbox."
tags: [silo, unraid, macos, transcoding, videotoolbox, homelab]
---

# Use a Mac mini as a Silo transcode node (Silo on Unraid)

Silo Server runs on an Unraid box. The Mac mini (Apple Silicon) acts as a **transcode node** and converts video with its own hardware (VideoToolbox), which is much faster than CPU transcoding.

The official Mac guide ([siloserver.org/docs/mac](https://siloserver.org/docs/mac)) assumes the server and the node are on the **same Mac**. This guide adapts it for a **server on Unraid, node on a separate Mac**.

## What changes compared with the official guide

| Official guide (same Mac) | This setup (Unraid + Mac) |
|---|---|
| `docker compose cp silo:... ./silo` on the Mac | `docker cp` on Unraid, then `scp` to the Mac |
| `--server http://localhost:8090` | `--server http://<UNRAID-IP>:<SILO-PORT>` |
| Node URL `http://host.docker.internal:8100` | Node URL `http://<MAC-IP>:8100` |

> **Placeholders used below**
> - `<UNRAID-IP>`: your Unraid server's LAN IP
> - `<SILO-PORT>`: the port you use for the Silo web UI (8090 by default)
> - `<MAC-IP>`: your Mac mini's LAN IP
> - `<CONTAINER>`: the Silo container's exact name on Unraid (mine is `Silo`)

## Requirements

- Silo Server running on Unraid (installed from Community Applications)
- An **Apple Silicon** Mac (the node binary is `silo-darwin-arm64`)
- [Homebrew](https://brew.sh) on the Mac
- Both machines on the same LAN, with SSH enabled on Unraid
- Mac not set to sleep

## Step 1: Install `ffmpeg-full` on the Mac

Silo's node installer requires Homebrew's **full** build. Plain `ffmpeg` is not enough.

```bash
brew install ffmpeg-full
```

If Homebrew reports a conflict with plain `ffmpeg`:

```bash
brew uninstall ffmpeg
brew install ffmpeg-full
```

Verify:

```bash
brew list --versions ffmpeg-full
ffmpeg -hide_banner -encoders | grep videotoolbox
```

You should see a version number and `h264_videotoolbox` / `hevc_videotoolbox`.

> Disk usage: `ffmpeg-full` itself is about 59 MB, and its dependencies add roughly 690 MB (about 750 MB in total). Some dependencies may be shared with other Homebrew packages.

## Step 2: Add the node in the Silo web UI

1. Open `http://<UNRAID-IP>:<SILO-PORT>` and go to **Admin > Playback > Nodes > Add Transcode**.
2. **Name:** `Mac`
3. **URL:** `http://<MAC-IP>:8100`
4. **Source access:** *Through the API servers* (the node needs no access to your media folders)
5. Select **Save**, then **Issue key**.
6. **Copy the Node key** and select **I saved the key**. The key is shown only once.

Find the Mac's IP:

```bash
ipconfig getifaddr en0
```

If that prints nothing, try `en1`. Reserve this IP in your router (DHCP reservation) so the node URL doesn't break later.

## Step 3: Copy the node binary out of the Silo container (on Unraid)

The binary is bundled inside the server container, so the node always matches the server version.

Community Applications installs containers from templates, not Compose files, so use plain `docker cp`. Container names are **case-sensitive**. Check yours first:

```bash
docker ps --format '{{.Names}}\t{{.Image}}' | grep -i silo
```

Then copy (replace `<CONTAINER>`):

```bash
docker cp <CONTAINER>:/usr/share/silo/nodes/silo-darwin-arm64 /tmp/silo
ls -lh /tmp/silo
```

Unraid's `/tmp` lives in RAM, so this is a safe temporary location (it disappears on reboot).

If the file isn't found, list what's in the container:

```bash
docker exec <CONTAINER> ls /usr/share/silo/nodes/
```

## Step 4: Copy the binary to the Mac (on the Mac)

```bash
scp root@<UNRAID-IP>:/tmp/silo ~/silo
chmod +x ~/silo
ls -lh ~/silo
```

The passphrase prompt is for your SSH key if you use key authentication; otherwise it's the Unraid root password. If SSH is disabled on Unraid, enable it under **Settings > Management Access**.

The file ends up at `~/silo` (`/Users/<you>/silo`). If macOS blocks it, remove the quarantine flag:

```bash
xattr -d com.apple.quarantine ~/silo
```

## Step 5: Install the node (on the Mac)

Run this **without `sudo`** (the installer refuses to run as root):

```bash
cd ~
./silo node install --server http://<UNRAID-IP>:<SILO-PORT>
```

Paste the **Node key** when prompted. Nothing is shown as you paste; that's normal.

The installer sets the node up as a service for your macOS account, waits until it's running, and prints the log path:

```
~/Library/Logs/Silo/node.log
```

If port 8100 is already in use, add `--port 8101` and change the node URL in Silo to match.

## Step 6: Verify

In **Admin > Playback > Nodes**:

- The node shows **Healthy**.
- **Acceleration** shows **VIDEOTOOLBOX** (hover for the check result). If not, open the pencil icon and set **Hardware Acceleration** to *VideoToolbox*.

Test a real transcode:

1. Play a video in the Silo web app.
2. In the player, open **Playback settings** and choose a **Streaming quality** below the video's own resolution.
3. The node's **Transcodes** count (Capacity block) should go up.

Watch the log while testing:

```bash
tail -f ~/Library/Logs/Silo/node.log
```

## Step 7: Keep the Mac available

- **Disable sleep:** *System Settings > Energy > Prevent automatic sleeping when the display is off*. A sleeping Mac stops transcoding.
- The node runs **while you're logged in** and restarts at each login. If the Mac mini is headless, enable automatic login.
- Allow incoming connections on port 8100 if the macOS firewall is on.
- Clean up on Unraid when done:

  ```bash
  rm /tmp/silo
  ```

## What to route to the node: remux vs transcode

- **Remux** only changes the container (for example MKV to MP4/HLS) and copies the video and audio streams without re-encoding. It is very light on CPU.
- **Transcode** re-encodes the video (lower bitrate or resolution, unsupported codecs, HDR tone mapping, burned-in subtitles). This is what VideoToolbox accelerates.

Because the node reads media **through the API server**, sending a remux to the Mac adds extra network hops for almost no CPU saving. A sensible split:

| Playback mode | Where |
|---|---|
| Direct play | Main server (Unraid) |
| Remux | Main server (Unraid) |
| Transcode | Mac node |

Check how your **Routing preset** labels these options; the default (*Silo Defaults*) sends conversions to the node and uses the server only when the node can't take a stream.

## Updating the node

After you update the Silo container on Unraid:

```bash
# On Unraid
docker cp <CONTAINER>:/usr/share/silo/nodes/silo-darwin-arm64 /tmp/silo

# On the Mac
scp root@<UNRAID-IP>:/tmp/silo ~/silo
chmod +x ~/silo
cd ~ && ./silo node install
```

With no options, the installer keeps the existing server address, key and port, and waits (up to 10 minutes) for active streams to finish before replacing the node.

## Removing the node

```bash
./silo node uninstall
```

Then delete the node in **Admin > Playback > Nodes** (trash icon > **Delete**) so it isn't left listed as *Unhealthy*. The log file stays on the Mac.

## Troubleshooting

| Symptom | Fix |
|---|---|
| `No such container: silo` | Container names are case-sensitive. Use `docker ps` to find the exact name (for example `Silo`). |
| Installer says `ffmpeg-full` is missing | Install it with `brew install ffmpeg-full`; plain `ffmpeg` won't do. |
| Installer refuses to run | Don't use `sudo`. |
| Node never becomes Healthy | Check the node key, the `--server` address, the node URL (`http://<MAC-IP>:8100`), the Mac firewall, and that both clocks are within 30 seconds of each other. |
| Node goes Unhealthy later | The Mac's IP probably changed (reserve it in your router), or the Mac went to sleep. |
| Port 8100 in use | Use `--port 8101` and update the node URL in Silo. |
| macOS blocks `./silo` | `xattr -d com.apple.quarantine ~/silo` |
| Silo isn't ready during install | The installer stops without changing anything; run it again once Silo is up. |

## References

- [Run Silo Server on a Mac (official docs)](https://siloserver.org/docs/mac)
