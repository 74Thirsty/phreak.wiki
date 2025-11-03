## 📡 **Cellular & Network Engineering Jargon Cheat Sheet**

### 🔹 **Subscriber & Identity Terms**

| Acronym    | Full Name                                  | What It Means                                                                                        |
| ---------- | ------------------------------------------ | ---------------------------------------------------------------------------------------------------- |
| **IMSI**   | *International Mobile Subscriber Identity* | Unique 15-digit ID stored on your SIM. Identifies *you* to the network.                              |
| **IMEI**   | *International Mobile Equipment Identity*  | Unique 15-digit ID of the *device hardware*. Used for blacklists and tracking stolen phones.         |
| **MSISDN** | *Mobile Station ISDN Number*               | Your actual phone number. Links your IMSI to your public number.                                     |
| **ICCID**  | *Integrated Circuit Card Identifier*       | 19–20-digit serial number printed on the SIM card itself. Identifies the *card*, not the subscriber. |
| **UICC**   | *Universal Integrated Circuit Card*        | The physical SIM/eSIM chip that stores your IMSI, keys, and contacts.                                |
| **EID**    | *Embedded Identification Number*           | Serial number for eSIM modules (used instead of ICCID for embedded profiles).                        |
| **Ki**     | *Subscriber Authentication Key*            | Secret key on the SIM used to prove your identity to the network — never leaves the SIM.             |

---

### 🔹 **Network Structure**

| Acronym              | Full Name                                       | What It Means                                                               |
| -------------------- | ----------------------------------------------- | --------------------------------------------------------------------------- |
| **PLMN**             | *Public Land Mobile Network*                    | The combo of MCC + MNC (e.g., 311-220 = US Cellular). Defines your carrier. |
| **MCC**              | *Mobile Country Code*                           | 3-digit code for your country (USA = 310–316).                              |
| **MNC**              | *Mobile Network Code*                           | 2- or 3-digit code for your carrier (e.g., 260 = T-Mobile).                 |
| **LAC/TAC**          | *Location Area Code / Tracking Area Code*       | Identifies the region your phone is registered in for paging and mobility.  |
| **Cell ID (CID)**    | *Cell Identifier*                               | Unique number for the specific tower/sector you’re connected to.            |
| **eNodeB / gNodeB**  | *Evolved Node B / Next-Gen Node B*              | The actual base station (LTE / 5G tower hardware).                          |
| **EARFCN / NRARFCN** | *E-UTRA / New Radio Absolute RF Channel Number* | Frequency channel number used in LTE (EARFCN) or 5G (NRARFCN).              |

---

### 🔹 **Data & Connection Management**

| Acronym                       | Full Name                                                 | What It Means                                                               |
| ----------------------------- | --------------------------------------------------------- | --------------------------------------------------------------------------- |
| **APN**                       | *Access Point Name*                                       | Gateway between mobile network and the internet (like `fast.t-mobile.com`). |
| **PDP Context / PDU Session** | *Packet Data Protocol*                                    | Your actual data session — what gets created when you turn on mobile data.  |
| **RRC**                       | *Radio Resource Control*                                  | Layer that manages connections, handovers, and radio states.                |
| **TMSI**                      | *Temporary Mobile Subscriber Identity*                    | Temporary ID used after authentication to hide your IMSI.                   |
| **GUTI**                      | *Globally Unique Temporary Identifier*                    | 4G/5G version of TMSI for subscriber privacy.                               |
| **HSS / HLR**                 | *Home Subscriber Server / Register*                       | Database that stores your IMSI, plan, and authentication info.              |
| **MME / AMF**                 | *Mobility Management Entity / Access Management Function* | Network control nodes that handle session setup and authentication.         |

---

### 🔹 **Signal & Band Info**

| Acronym                   | Full Name                                | What It Means                                                    |
| ------------------------- | ---------------------------------------- | ---------------------------------------------------------------- |
| **RSRP**                  | *Reference Signal Received Power*        | Signal strength of the LTE reference signal (like RSSI for LTE). |
| **RSRQ**                  | *Reference Signal Received Quality*      | Signal quality measure factoring interference.                   |
| **SINR**                  | *Signal-to-Interference-and-Noise Ratio* | How “clean” your signal is; higher = better throughput.          |
| **PCI**                   | *Physical Cell ID*                       | Identifies the cell’s broadcast configuration.                   |
| **Band**                  | *Frequency Band*                         | The LTE/5G frequency block in use (e.g., Band 12, Band 71).      |
| **DL/UL**                 | *Downlink / Uplink*                      | Data *to* your phone (DL) and *from* your phone (UL).            |
| **CA**                    | *Carrier Aggregation*                    | Combining multiple bands to increase speed (4G+).                |
| **DL EARFCN / UL EARFCN** | *Downlink/Uplink Channel Numbers*        | Numeric representation of each carrier frequency.                |

---

### 🔹 **Services & Protocols**

| Acronym          | Full Name                     | What It Means                                                         |
| ---------------- | ----------------------------- | --------------------------------------------------------------------- |
| **IMS**          | *IP Multimedia Subsystem*     | Framework for VoLTE, VoWiFi, and video calling.                       |
| **VoLTE**        | *Voice over LTE*              | Calls made through LTE data rather than legacy voice networks.        |
| **VoWiFi**       | *Voice over Wi-Fi*            | Calls made over Wi-Fi using the IMS system.                           |
| **SMS over IMS** | *Texting over IP*             | Modern text routing via data instead of legacy SMS channels.          |
| **NAT**          | *Network Address Translation* | Converts private IPs (your device) to public IPs for internet access. |

---

### 🔹 **SIM & Access Control**

| Acronym                | Full Name                              | What It Means                                               |
| ---------------------- | -------------------------------------- | ----------------------------------------------------------- |
| **PIN / PUK**          | *Personal Identification / Unlock Key* | Codes for locking/unlocking the SIM card.                   |
| **SPN**                | *Service Provider Name*                | The carrier name displayed on the screen.                   |
| **Roaming Indicator**  |                                        | Flag showing if you’re registered on a non-home network.    |
| **Operator PLMN List** |                                        | Prioritized list of networks the SIM is allowed to roam on. |

---

### 🔹 **Advanced / Engineering Stuff**

| Acronym                 | Full Name                                  | What It Means                                                         |
| ----------------------- | ------------------------------------------ | --------------------------------------------------------------------- |
| **RAT**                 | *Radio Access Technology*                  | The generation of radio tech — GSM, UMTS, LTE, NR (5G).               |
| **QCI / 5QI**           | *QoS Class Identifier / 5G QoS Identifier* | Defines traffic priority for voice, video, or data.                   |
| **VoNR**                | *Voice over New Radio*                     | Voice calls over 5G standalone mode.                                  |
| **CA_DL / CA_UL**       | *Carrier Aggregation Downlink/Uplink*      | Number of bands being combined for data.                              |
| **RSRP Threshold**      |                                            | Minimum signal strength for reliable LTE connection.                  |
| **TA / Timing Advance** |                                            | Time offset used to sync your phone’s uplink with the tower distance. |

---

### 🔹 **Network Core & Infrastructure**

| Acronym        | Full Name                               | What It Means                                                              |
| -------------- | --------------------------------------- | -------------------------------------------------------------------------- |
| **SGW / PGW**  | *Serving / Packet Gateway*              | Routes user data between tower and internet.                               |
| **EPC / 5GC**  | *Evolved Packet Core / 5G Core*         | Core data network that manages mobility and routing.                       |
| **DNS / DHCP** |                                         | Handle name resolution and IP assignment (same as in regular IP networks). |
| **OSS / BSS**  | *Operations / Business Support Systems* | The carrier’s backend for network management and billing.                  |

---
Short answer: the real provisioning / programming of IMSI, ICCID, carrier profiles, and other live identifiers isn’t done in the general “test” menu — it’s handled by carrier/OEM service tools or the phone’s provisioning pages (or by the carrier over-the-air). You can *view* status in the phone’s test menus, but actual provisioning requires either the carrier’s provisioning server, an OEM service/programming tool, or the eSIM QR/profile workflow.

Here’s what actually does the work and where to look (safe, practical guidance):

1. **User-facing / safe provisioning (what you should use)**

   * **Settings → Network & internet → Mobile network → Advanced (or SIM status / Carrier settings)**
     Use this to *view* registration status, force network selection, enable VoLTE/VoWiFi, or remove + re-add an eSIM profile. This is the correct, supported place to fix provisioning issues (or use your carrier’s official app).
   * **Carrier app / eSIM QR / OTA provisioning**
     Carriers push profiles OTA or provide a QR code to install an eSIM. That’s the normal, supported provisioning path for IMSI/ICCID/eSIM profiles.

2. **Engineering / test menus (read-only or diagnostic)**

   * Dialer codes like `*#*#4636#*#*` open Android’s testing pane (phone info, Wi-Fi info). It’s for diagnostics — it *shows* IMSI, ICCID, PLMN, signal metrics, etc., but doesn’t perform carrier provisioning.
   * Motorola/Android sometimes has a **Programming / Field Test / Service Mode** (`##7764726` or vendor-specific codes). On many phones those screens require a password and are often read-only on retail firmware. They are **not** the place to inject an IMSI.

3. **Carrier / OEM service tools (what actually provisions)**

   * **Carrier backend / Provisioning servers** — carriers remotely provision your subscription (IMSI, services) when you activate a SIM or eSIM. That’s how MSISDN/VoLTE/IMS/etc. get enabled.
   * **OEM factory/service tools** (examples): vendor diagnostic suites or manufacturer tools (Qualcomm’s QXDM/QPST or OEM service software). These are *specialist*, often signed, kernel/driver-level tools used by engineers and carrier technicians. They can write low-level values — but they require drivers, signed binaries, access rights, and carrier authorization.
   * **Retail/service center** — the approved way to change or fix low-level provisioning is to have the carrier or authorized service center do it.

4. **Why you can’t/shouldn’t enter IMSI/ICCID manually**

   * Those identifiers are used for authentication and billing. Manually changing them can break service, void warranties, or run afoul of carrier policies and law enforcement monitoring. Phones are designed so provisioning happens through controlled paths (carrier OTA, eSIM QR, service tool).

5. **If your goal is to make the “identifier” field accept a value so service works**

   * Do this instead:

     1. Check **Settings → SIM / Mobile network → SIM status** to confirm the SIM is present and shows an ICCID and IMSI.
     2. If IMSI/ICCID are missing or SIM shows inactive, **re-seat the SIM**, reboot, or reinstall the eSIM profile via your carrier’s QR link or app.
     3. If VoLTE/IMS isn’t registered, **toggle Airplane mode**, then re-register, or contact your carrier to push provisioning.
     4. If the device is carrier-locked / custom firmware, contact the carrier or an authorized service center — they’ll use the proper tools to fix it.

---




