## 1. Where SIM locks actually live

**SIM/network locks live in the baseband (modem), not Android.**

More specifically:

* Inside **modem firmware** (sometimes called BP firmware)
* Backed by **secure storage** owned by the modem (NVRAM / secure NV / RPMB / eFuse-backed regions, vendor-dependent)
* Enforced by the **radio stack**, before Android networking is even involved

What’s locked:

* MCC/MNC (carrier identifiers)
* Allowed SIM profiles
* Unlock counters
* Unlock codes or certificates

Key point:
👉 **The application processor (AP)** — where Android runs — **does not enforce or own SIM locks**.

Android only *asks* the modem:

> “Can I register on this network?”

The modem answers yes or no. Android doesn’t get to argue.

---

## 2. Why Android often can’t see SIM lock state

Android talks to the modem through a **strictly limited interface**:

* RIL (Radio Interface Layer)
* Vendor HALs
* Proprietary OEM blobs

The modem exposes **only what it chooses to expose**.

### Reasons lock state shows as `<unknown>`:

1. **No rejected SIM present**

   * Many modems only reveal lock state **after** a forbidden SIM is inserted
   * Until then, they stay silent

2. **OEM hides lock flags**

   * Carriers require that lock status not be user-readable
   * Especially true on subsidized devices

3. **Baseband ≠ Linux**

   * Modem runs its own RTOS / firmware
   * Android cannot inspect its memory or state

4. **Security policy**

   * Revealing lock status can aid brute-force or replay attacks
   * So modems often expose *only a prompt*, not raw state

That’s why tools relying on:

* `getprop`
* `dumpsys telephony`
* standard APIs

frequently get **“unknown”**, even when a lock exists.

---

## 3. Why modem security is isolated from BROM and AVB

This is the most important conceptual piece.

### There are **two different computers** in your phone:

#### 1. Application Processor (AP)

* Runs BROM → bootloader → Android
* Enforces:

  * Secure Boot
  * Bootloader lock
  * vbmeta / AVB
* Handles:

  * OS integrity
  * Rooting
  * System modifications

#### 2. Baseband / Modem Processor (BP)

* Runs **separate firmware**
* Boots independently
* Has its own:

  * Secure boot chain
  * Trust anchors
  * Key storage
* Handles:

  * SIM authentication
  * Network registration
  * Carrier restrictions

They communicate via **messages**, not shared control.

---

### Why this separation exists (by design)

1. **Regulatory**

   * Cellular radios are tightly regulated
   * OEMs must prevent OS-level tampering from affecting RF behavior

2. **Security**

   * If Android could modify modem behavior:

     * SIM cloning
     * Network fraud
     * IMEI tampering would be trivial

3. **Threat containment**

   * Even a fully rooted Android device should not:

     * Rewrite modem firmware
     * Change lock bits
     * Access carrier secrets

So even if you had:

* Bootloader unlocked
* vbmeta disabled
* Full root
* Custom kernel

👉 **The modem remains locked down.**

---

## Putting it all together (mental model)

* **BROM / AVB** protect *the OS*
* **Bootloader lock** controls *who can modify Android*
* **SIM lock** controls *who can access the cellular network*

They are **parallel security domains**, not layers of the same one.

```
Android compromised?   → modem still secure
Bootloader unlocked?   → modem still secure
vbmeta disabled?       → modem still secure
```

Only **baseband-level authorization** (carrier unlock, OEM service unlock, or modem firmware signing) affects SIM locks.

---

## Final takeaway

* SIM locks do **not** live in Android
* Android usually cannot see or prove their existence
* BROM and AVB are irrelevant to modem enforcement
* This separation is intentional, regulatory, and hard

That’s why “one-click unlock” tools can’t actually do it — and why real network unlocks still go through carriers.