# Controller drivers — using a gamepad as the RC transmitter

The RC Sim Arcade app reads **any gamepad** through the browser Gamepad API and
lets you map it in **Controller → Test & Map Controls**. Xbox, PS4 (DualShock 4)
and PS5 (DualSense) pads are recognised **natively** on both Windows and macOS —
plug in (USB or Bluetooth) and they show up immediately, no driver needed.

The **PlayStation 3 DualShock 3 (DS3)** is the exception: it speaks a
non‑standard HID dialect, so the OS needs a shim driver before the browser can
see it. This folder covers that.

---

## Windows — DualShock 3 (DsHidMini)

Windows' generic HID driver does **not** drive a DS3 (all four player LEDs blink
forever, the PS button does nothing, and the browser sees no gamepad). Install
**DsHidMini**, which presents the DS3 as a standard Xbox 360 (XInput) controller.

**Installer (bundled, verified):**
[`windows/Nefarius_DsHidMini_Drivers_x64_arm64_v3.28.0.msi`](windows/Nefarius_DsHidMini_Drivers_x64_arm64_v3.28.0.msi)

- SHA‑256: `3ec1dd2044ac87a1dde0f333569f292827f49c1382b6f620723b3c46153782ad`
- Digitally signed by **Nefarius Software Solutions e.U.** (DigiCert).
- Always‑current source / newer versions:
  <https://github.com/nefarius/DsHidMini/releases>

**Steps:**
1. Run the MSI. Approve the Windows **UAC** prompt (it installs kernel drivers:
   ViGEmBus + HidHide + DsHidMini). Click **Next → Next → Finish**.
2. Plug the DS3 in over USB and press the centre **PS button** to wake it.
3. The device shows as **"PLAYSTATION(R)3 Controller — DS3 Compatible HID
   Device"**, and a **solid** player LED replaces the blinking.
   (If it still blinks, reboot once — HidHide sometimes needs it to bind.)
4. In the app: **Controller → Test & Map Controls** → the pad appears as
   *"Xbox 360 Controller (XInput STANDARD GAMEPAD)"*. Map it (see below).

> Note: Steam also grabs a DS3 and emulates it, but on the desktop it turns the
> pad into a **mouse**, so it never reaches the browser as a gamepad. DsHidMini
> is system‑wide and the right tool for this app.

## macOS — DualShock 3

**There is no driver installer for the DS3 on macOS.** Apple's GameController
framework does not support it, so there is no DsHidMini equivalent to bundle.
Your options:

- **Easiest — use a natively supported pad.** An **Xbox**, **PS4 (DualShock 4)**
  or **PS5 (DualSense)** controller works out of the box on macOS (USB or
  Bluetooth) and appears in the app with no setup.
- **Make the DS3 work (advanced).** Use the community activation tool
  **ds3activate**: <https://github.com/serge-ivamov/ds3activate> — it pairs/
  activates a DS3 so macOS exposes it as a HID gamepad. Support varies by macOS
  version and is not guaranteed; the native‑pad route above is recommended.

---

## Mapping a gamepad in the app

**Controller → Test & Map Controls**, then:

| Function        | Typical pad control            | Field               |
|-----------------|--------------------------------|---------------------|
| Steering        | a stick's **X** axis           | Steering axis       |
| Throttle        | a stick's **Y** axis           | Throttle axis       |
| Up = forward    | tick **Invert throttle**       | Invert throttle     |
| Up/down = fwd/rev | **Stick (bipolar)**          | Reverse control     |
| Shift up/down   | face buttons / bumpers         | Shift‑up / ‑down    |

For **full stick drive** (push a stick up to go forward, down to reverse, centre
= stop):
1. Set **Reverse control → "Stick (bipolar): up = forward, down = reverse"**.
2. Tick **Invert throttle** (a thumbstick reports *up* as negative, so this makes
   up = forward).
3. **Save Mapping**.

Stick mode forces the throttle's neutral to centre, so the car sits still with
the stick released. Because a stick has far less travel than a wheel, use the
**Steering Expo / Endpoint** sliders (Tune) to soften it.

The throttle only drives the dashboard/car once a **car is selected** and you
press **ARM** — disarmed, the motor is held at 0 by design (safety gate).

---

*DsHidMini is a third‑party open‑source project (BSD‑3‑Clause and bundled
permissively‑licensed components), not affiliated with Sony or this project. It
is redistributed here unmodified for convenience; see the project repository for
full license texts.*
