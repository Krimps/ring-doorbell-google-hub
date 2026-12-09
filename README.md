# Live Ring Doorbell on a Google Hub

> **TL;DR:** My Ring doorbell shows **live** on my Google Hub for 30 seconds when pressed, then the Hub goes back to its normal clock/photo screen — no Nest devices involved.

**Quick context:** I have a Ring doorbell camera, but I don't have a Nest doorbell or Nest camera, and I didn't have a Nest Hub either — just a Google Hub. This was all vibe-coded with AI help, with lots of trial and error along the way, so double-check every IP and entity ID against your own setup before copying it.

## ✨ What it does

- 🔔 Press Ring → Google Hub shows the **live** feed within a few seconds
- ⏱️ Stays on for **30 seconds**, then returns to the normal clock/photo screen
- 🚫 No official Ring event trigger needed (see the gotcha below)

## 🧰 Parts list

| Piece | Role |
|---|---|
| Ring-MQTT + Mosquitto | Bridge Ring → RTSP + MQTT ding topic |
| Home Assistant | Generic Camera + automation |
| DashCast (AlexxIT WebRTC) | Casts the RTSP stream to Google Hub |
| Google Hub | Display |

## 🔁 How it works

```text
Ring button → Ring-MQTT (ding/state ON) → HA MQTT trigger → DashCast → Google Hub
```

## 🛠️ Setup

### 1️⃣ Ring-MQTT + Mosquitto (Docker)

Use [`docker-compose.yml`](docker-compose.yml) from this repo.

- `mosquitto.conf`: `listener 1883`, `allow_anonymous true`, `persistence false`, `log_dest stdout`
- `data/config.json`: copy from [`config.json.example`](config.json.example)

Start the stack, open `http://<DOCKER_HOST_IP>:55123`, and sign in to Ring with 2FA. Then find your RTSP live path and ding topic in the logs:

```bash
docker logs ring-mqtt | grep -E 'stream_Source|ding/state'
```

Replace the container IP with your Docker host's LAN IP:

```text
rtsp://<DOCKER_HOST_IP>:8554/<CAMERA_ID>_live
```

> GHCR anonymous pulls were denied for the author, so the compose file uses the Docker Hub image. Don't expose 8554/55123 to the internet, and consider setting `livestream_user`/`livestream_pass` in `config.json`.

### 2️⃣ Home Assistant: Generic Camera + MQTT

- Add a **Generic Camera**: stream source = the RTSP URL above, Force RTSP over TCP **ON**
- Copy its **exact** entity ID from Developer Tools → States (filter `camera.`). Don't guess it — HA's generated ID may not match the name you entered.
- Add the **MQTT integration**: broker `<DOCKER_HOST_IP>`, port `1884` (whatever host port you mapped), blank username/password, protocol 5 is fine.

### 3️⃣ DashCast to the Hub

Install the AlexxIT **WebRTC** integration, restart Home Assistant, and add the entry leaving the URL blank (API/RTSP defaults on).

Point DashCast at the **Generic RTSP camera**, not the official Ring `live_view` entity — that one only offers a JPEG/MJPEG fallback and fails with a codec mismatch (`vendor:jpeg => video:h264`).

Test it first:

```yaml
action: webrtc.dash_cast
data:
  entity_id: <NEST_HUB_MEDIA_PLAYER>
  entity: <GENERIC_CAMERA_ENTITY>
  hass_url: http://<HA_IP>:8123
  force: true
  extra:
    mode: webrtc,mse
```

> Note: `entity_id` must be under `data:` for this service.

DashCast works over local HTTP, so no HTTPS/Nabu Casa is needed.

### 4️⃣ Automation

> ⚠️ **Use the MQTT trigger only.** On HA 2026.12 the official Ring event entity stayed `unknown` (push listener crashes with `FcmPushClient: Incorrect padding`), so it never fires on a real press. Adding it as a "backup" trigger re-ran the automation ~30s later when HA next polled Ring — one trigger source, one run.

See [`automations.yaml.example`](automations.yaml.example), replace the `<...>` placeholders with your exact IDs/topic, merge it into your `automations.yaml`, then reload automations. Test with a real press: live within a few seconds, back to normal after ~30 seconds, **once only** (wait a full 2 minutes to confirm).

## ⚠️ Gotchas worth knowing

1. **Use IPs everywhere** — Internal URL, `hass_url`, and stream URLs. Cast devices handle `.local` names badly.
2. **Copy exact entity IDs** from Developer Tools → States. HA's generated IDs surprised the author twice.
3. **Check port conflicts first** (`ss -ltnp`, `docker ps`) — 1883 and 8554 are commonly taken.
4. **Reserve IPs** for HA, the Docker host, and the Hub. Several URLs hard-code them.
5. **Manual Run ≠ real press.** If it works manually but not on a press, suspect the trigger first.
6. **Startup delay is normal** — Ring needs a few seconds to establish the live session.

## 🤖 Vibe-code it with AI

See [`AI_PROMPT.md`](AI_PROMPT.md) for a copy-paste prompt that walks an AI coding agent (Claude Code / OpenCode) through this whole setup. Fill in the `<...>` placeholders and store your HA token in a local env file — never commit secrets.

## 🔒 Security notes

- Keep all of this on your LAN only. Do not port-forward 8123, 8554, 55123, or MQTT.
- Never commit `data/config.json` (may contain credentials), `data/ring-state.json` (refresh token), HA tokens, or signed video URLs. They are git-ignored in this repo by default rules — check before pushing.
- Consider RTSP livestream credentials (`livestream_user`/`livestream_pass`) if anyone else is on your network.

Happy to answer questions — hope this saves someone else the trial and error!
