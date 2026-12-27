# Remote — universal TV remote (Android)

Custom universal remote for the Galaxy S25 Ultra. IR (via a USB-C blaster) for
any TV, plus Wi-Fi control for smart TVs.

---

## 1. The IR hardware — read this before buying

The S25 Ultra has **no built-in IR**, so IR comes from a USB-C dongle. There is
**no universal protocol** for these dongles, so this app drives the one type it
can without a vendor SDK:

**Buy an *analog audio-type* USB-C IR blaster.** These have no app of their own —
they emit IR straight off the phone's audio output, which is exactly what this
app generates. Search terms: "USB-C IR blaster audio", "USB Type-C infrared
transmitter for phone".

Honest heads-up: Samsung filters audio output on some models, so IR may be weak
or silent on the S25 Ultra. If it doesn't fire, it's that hardware path — not the
app. Fallback if so: a Wi-Fi IR hub (BroadLink RM4 mini) — tell me and I'll add a
driver for it.

---

## 2. Getting the APK onto your phone (no laptop needed beyond one upload)

1. Make a free account at github.com.
2. New repo → name it `remote` → **upload** this whole folder (drag the files in,
   or "upload files").
3. The build runs automatically. Open the **Actions** tab → latest run → wait for
   the green tick (~3–4 min).
4. Open that run → **Artifacts** → download `UniversalRemote-apk` → unzip →
   `app-debug.apk`.
5. On the phone, open the APK and allow "install unknown apps". Done.

Re-upload / re-push any time I change the code and a fresh APK builds itself.

---

## 3. What works now

- **IR remote** — Samsung, LG, Sony codes built in (power, volume, channel,
  input, nav, numbers). "Try all power codes" sweeps every known code for TVs
  whose brand isn't listed.
- **Wi-Fi scan** — finds Samsung / LG / Roku / Google TV on your network by IP.
- **Wi-Fi control** — **Roku works now** (no pairing). Samsung / LG / Google TV
  are detected and come in the next build (they need a one-time "allow" on the TV).

## 4. Next build

- Samsung / LG / Google TV Wi-Fi control (with the TV's pairing step)
- IR "Learn" mode (capture a real remote — needs a learning-capable dongle)
- Bigger built-in IR code database
- Your own app name, icon, colours

Built for Aryan. v1.
