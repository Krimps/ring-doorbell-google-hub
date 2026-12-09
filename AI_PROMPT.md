You are a senior Home Assistant + Docker agent. Build and verify a **live Ring doorbell feed on my Google Hub**.

Context: I have a Ring doorbell camera. I don't have a Nest doorbell/camera, and I didn't have a Nest Hub either — just a Google Hub. Discover its exact `media_player` entity in HA; don't assume the name.

## Access
- Umbrel/HA host: `<HA_IP>`, SSH user: `<SSH_USER>`
- HA URL: `http://<HA_IP>:8123`
- HA token: read `HA_TOKEN` from my local env file `<PATH_TO_ENV_FILE>`. Never print tokens, passwords, 2FA codes, signed URLs, or device IDs in your report.

## Rules
- Back up `automations.yaml`/`configuration.yaml` first and tell me the backup path.
- Be idempotent: verify working components instead of reinstalling/deleting them.
- Never expose ports 8123, 8554, 55123, or MQTT to the internet. LAN only.
- Stop and ask me only for: Ring login/2FA, Hub pairing or permission taps, opening TV apps with the remote, or pressing the physical doorbell.
- Turn off any test cast/live session you start.

## Steps

**1. Inventory** — Docker containers/ports in use (1883, 8554, 55123, 8123), HA version, and exact entity IDs for the Ring ding event, Ring camera, and Hub Cast player. Use IPs, not `.local`, for HA URLs.

**2. Ring-MQTT bridge** — Create `~/ring-live` with Mosquitto + `tsightler/ring-mqtt` (Docker Hub if GHCR denies anonymous pulls). Mosquitto host port: use a free one (1884 if 1883 is taken), config allow_anonymous on LAN, persistence off. Ring-MQTT config.json mqtt_url must use the compose service name internally (`mqtt://mosquitto:1883`). Start containers, check logs. Pause for me to log into `http://<DOCKER_HOST_IP>:55123` with Ring + 2FA. From logs find `stream_Source` and the `ding/state` topic, replace the container IP with the Docker host LAN IP, and verify with `ffprobe` (expect H.264).

Note: the official HA Ring `live_view` entity is WebRTC-only and fails `camera.play_stream`/MSE — do not use it as the DashCast source.

**3. Generic Camera** — Add it in HA with stream source `rtsp://<DOCKER_HOST_IP>:8554/<CAMERA_ID>_live`, Force RTSP over TCP on. Then read back its **exact** entity ID from HA states and use that exact ID everywhere (don't assume `camera.front_door_live`).

**4. DashCast test** — Install AlexxIT WebRTC (manual `custom_components/webrtc` is fine), restart HA, add the entry with URL blank. Test with the **Generic Camera** entity:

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

**5. Automation** — Back up `automations.yaml` first. Create/update only this automation, using the exact IDs/topic you discovered. Use the MQTT trigger only (on HA 2026.12 the official Ring event entity can stay `unknown` due to the FCM push crash, and adding it as a second trigger can re-fire the automation ~30s later):

```yaml
- id: ring_doorbell_hub_preview
  alias: "Ring Doorbell to Google Hub Live"
  trigger:
    - platform: mqtt
      topic: "ring/<LOCATION_ID>/camera/<CAMERA_ID>/ding/state"
      payload: "ON"
  action:
    - action: webrtc.dash_cast
      data:
        entity_id: <NEST_HUB_MEDIA_PLAYER>
        entity: <GENERIC_CAMERA_ENTITY>
        hass_url: http://<HA_IP>:8123
        force: true
        extra:
          mode: webrtc,mse
    - delay:
        seconds: 30
    - action: media_player.turn_off
      target:
        entity_id: <NEST_HUB_MEDIA_PLAYER>
```

Validate YAML, reload automations via HA, and check logs.

**6. Verify** — Manual-run the automation: live video should appear on the Hub within seconds, stay ~30 seconds, then return to the clock/photo screen. Wait a full 2 minutes to confirm it runs **once only**. Then ask me to press the real doorbell for the final end-to-end test.

Report: backup path, discovered IPs/entity IDs (no secrets), files changed, containers/ports used, tests passed/failed with exact errors, and any remaining manual steps. Include the final automation block.
