# Dryer Listener (M5Stack Atom Echo)

ESPHome firmware that turns an M5Stack Atom Echo into a listener for the LG dryer's
end-of-cycle song. When it hears the song it sends a push notification to
`notify.mobile_app_adams_iphone_17` through Home Assistant, and turns on
`binary_sensor.dryer_listener_dryer_song_detected` for 30 seconds.

File: `dryer-listener.yaml`, written for **ESPHome 2026.11** (the ESPHome Device Builder
app in Home Assistant).

## How it recognises the song
The dryer plays its tune on a piezo buzzer, so each note is an almost pure tone. Tumbling
and fan noise spread over many frequencies. Every 32 ms the Atom takes a 1024-point FFT
of the microphone (600–5000 Hz) and asks:

1. **Tonality:** how much of the sound sits in the single strongest peak?
2. **Note:** if the sound is tonal and loud enough, it is rounded to the nearest musical
   note. A note counts once it lasts about 64 ms.
3. **Song:** the steps between the recent notes (in semitones) are compared with the LG
   song's steps. Each step that matches scores 2, a step one semitone off scores 0, and a
   wrong or missing step costs 1 (Smith-Waterman alignment). When the microphone misses a
   note, two song steps arrive as one (C#7 F#7 F7 heard as C#7 F7); a heard step that
   equals 2 or 3 song steps in a row scores 1 per song step it covers. The whole song
   played cleanly scores 48. **20** counts as the song (since firmware 1.3.0; it was 26).

The LG song was measured from a recording of the dryer (`Dryer_done.mp3`, 10 s). Its notes
are C#7 F#7 F7 D#7 C#7 A#6 B6 C#7 D#7 G#6 A#6 B6 A#6 C#7 C#7 F#7 F7 D#7 C#7 F#7 F#7 G#7 F#7
F7 D#7 F7 F#7, between 1,656 and 3,328 Hz. Steps are compared rather than notes, so a
model that plays it a little higher or lower, or faster or slower, still matches. After a
song it stays quiet for 3 minutes.

A fan whine, button beeps, a short power-on chime or another tune do not follow those
steps, so they score low. If the LG washer plays the **same** song it will match too (see
Tuning).

Turn off **Only the LG song** to go back to "any melody": then **Notes needed** (8) and
**Different pitches needed** (4) within **Song window** (12 s) decide instead.

## 1. Add the secrets
The firmware joins the **SKInet_IoT** Wi-Fi network by itself. Put these two lines in
`secrets.yaml` next to `dryer-listener.yaml` (or in **ESPHome Device Builder → Secrets**):

```yaml
dryer_listener_api_key: "<the key Claude gave you in chat>"
skinet_iot_password: "<the SKInet_IoT Wi-Fi password>"
```

The key is not in this repo, because secrets never go here. To make your own key instead,
use any 32 random bytes in base64 (ESPHome's docs page for the API has a generator).

## 2. Create the device in ESPHome Device Builder
1. **+ New device → Continue → Skip** (or "Empty configuration"), name it `dryer-listener`.
2. **Edit**, replace everything with the contents of `dryer-listener.yaml`, **Save**.
3. **Validate**: it should say the configuration is valid.

## 3. Flash the Atom Echo (USB, first time)
It was first flashed from a Mac with the ESPHome command line, in the project folder
(`~/Projects/Washer-Notification`), with the Atom on USB:

```bash
uv venv --python 3.12 .venv && uv pip install --python .venv/bin/python esphome==2026.11.3
.venv/bin/esphome compile dryer-listener.yaml
# Erase first: a Wi-Fi network saved on the device replaces SKInet_IoT from the config.
.venv/bin/python -m esptool --port /dev/cu.usbserial-XXXX erase_flash
.venv/bin/esphome upload dryer-listener.yaml --device /dev/cu.usbserial-XXXX
```

Find the port with `ls /dev/cu.usbserial-*`. The erase also resets the settings you can
tune back to their defaults. After that, changes can go over Wi-Fi:
`.venv/bin/esphome run dryer-listener.yaml --device dryer-listener.local`.

The ESPHome Device Builder in Home Assistant works too (**⋮ → Install**). Flashing over USB
replaces whatever firmware the Atom had.

## 4. Add it to Home Assistant
1. **Settings → Devices & services**: Home Assistant should show **Dryer Listener** as
   discovered. **Add**, then paste the same API key.
2. Open the ESPHome integration → **Dryer Listener → Configure** (the gear), turn on
   **Allow the device to perform Home Assistant actions**, and submit. Without this the
   notification is blocked.
3. Press **Send test notification** on the device page (or the Atom's front button). Your
   iPhone should get "Test notification from the Atom Echo in the laundry room".
4. Optional: delete the old offline Atom Echo entry that this unit replaced.

Put the Atom within a few metres of the dryer, in the open, but not on the dryer itself.
Vibration and the drum are loud up close.

## 5. Tuning with the first real cycle
Open the device page and watch these while the dryer finishes:

| Entity | What it tells you |
|---|---|
| Sound level (dBFS) | Loudest sound each second. Note what it reads while the dryer runs, and during the song. |
| Tonality (%) | Near 100 for a buzzer note, low for drum noise. |
| Recent notes | The notes it heard, e.g. `C7 D7 E7 …`. |
| Notes in window | Notes counted in the last 12 s. |
| Song match | How well the recent notes follow the LG song (20 = detected, 48 = perfect). |

The ESPHome **Logs** window also prints a line for every note. The blue LED flashes on each
note it counts (turn off with **Flash LED on each note**). It flashes green 5 times on a
detected song.

- **Song not detected and few notes listed:** lower **Loudness needed** (e.g. to a few dB
  below the song's Sound level) or **Tonality needed** (e.g. 40%).
- **Song not detected but notes listed:** check the highest **Song match** it reached and
  set **Song match needed** a few points below it (not under about 16: random notes from
  the whole range scored at most 15 in testing; random notes using only the song's own
  pitches reached 20 in 2% of tries). If Recent notes looks different from the notes above, your model plays
  another tune: turn off **Only the LG song** and use the any-melody settings.
- **False alarms:** raise **Song match needed** (up to about 40). If the washer plays the
  same song, turn off **Phone notifications** and make a Home Assistant automation that
  triggers on `binary_sensor.dryer_listener_dryer_song_detected` only when the dryer's
  vibration sensor (`binary_sensor.dryer`) was on in the last few minutes.
- **Pretend the song played** (diagnostic button) runs the full notification path without
  sound.

All settings are kept across restarts.

## 6. Phone alerts (Home Assistant)

The Atom only detects the song; Home Assistant sends the alerts. The Atom's own
**Phone notifications** switch is off.

- **Dryer:** the automation **Dryer done - phone alert** runs when **Dryer song
  detected** turns on. **Washer:** **Laundry - Washer done** (Aqara vibration sensor).
  The old vibration automation **Laundry - Dryer done** still tracks the dryer running
  but no longer sends a phone alert.
- Both call the script **Laundry done - notify people**
  (`script.laundry_done_notify`). For each of Adam, Katie and Maddie it sends an alert
  only when:
  - their switch is on: **Alert Adam**, **Alert Katie**, **Alert Maddie** on the Dryer
    Listener device page (Settings > Devices & services > ESPHome), next to the loud
    hours. If the Atom is offline, these count as on, so washer alerts still go out, and
  - they are not clearly away: their person entity is `home`, `unknown` or
    `unavailable`. `not_home` or another zone skips them, so a phone with location
    off still gets the alert.
- Between the Atom's **Loud alerts from** and **Loud alerts until** times (8:00 and
  22:00 at first, set on the Dryer Listener device page) the alert is a critical one at
  full volume, which plays even on silent or Do Not Disturb. Outside those hours it is
  a normal notification.
- The loud alert's sound is `sounds/laundry_attention.caf`: an original two-tone alert
  followed by the Jarvis voice (the Home Assistant ElevenLabs voice) saying "Pardon the
  interruption. The laundry needs your attention." (`sounds/` is kept out of git.)
  iOS plays one sound per notification, and Apple's own critical sound can't be copied
  into a custom file.
- To put a sound on an iPhone: copy the .caf to the phone, then in the Home Assistant
  app use Settings > Companion App > Notifications > Sounds to import it. The app
  converts it and names it `.wav` (`laundry_attention.wav`), which is the name the
  automations use. A folder made by hand in the Files app is not read by the app.
  Each phone needs the import; without it the phone plays the default sound.

## Testing done
- The config validates with ESPHome 2026.11.3 with no warnings.
- The analysis code (the `interval` lambda) was compiled with g++ in a desktop harness and
  fed audio:
  - **The real recording** (resampled to 16 kHz, mixed into simulated dryer noise) was
    detected every time: at all noise levels up to the song and noise being about equally
    loud, at 30% volume, and 6% faster/higher and 10% slower/lower. It was missed when the
    song was clearly quieter than the noise.
  - **Not detected:** dryer noise alone, a wobbling fan whine, a 4-note chime, six identical
    beeps, and a made-up 12-note melody (scores 0–9). 1,000 random 25-note melodies in the
    same pitch range scored at most 21.
- **On the real Atom Echo** (built with ESPHome 2026.11.3 on a Mac, flashed over USB):
  it compiled with no warnings (RAM 48%, flash 51%). The recording was played from the
  Mac's speaker next to the Atom: the microphone heard the notes at 94–99% tonality
  around -30 to -40 dBFS, and the song was detected after 15 notes ("match 26").
- **Real dryer (firmware 1.2.0, threshold 26):** it often misses a note or two (F#7 and
  D#7 most often), which cost points. One song scored 25 and was missed. Another was cut
  off after about 8 seconds, scored 12 and was missed. With the 1.3.0 missed-note scoring
  those two score 34 and 22, the cleanly heard song scores 28, and the whole song 48.
