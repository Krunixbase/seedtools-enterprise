# **SeedTools Ransomware Behavior Matrix v1.0**
*(SeedTools Enterprise — Behavioral Analysis Module)*

## 🎯 Module Purpose
The SeedTools Ransomware Behavior Matrix v1.0 is a **ransomware behavior matrix**, presenting:

- deterministic characteristics of each family,
- encryption techniques,
- destruction techniques,
- data leakage techniques,
- extortion techniques,
- propagation techniques,
- stealth techniques,
- communication techniques with C2,
- connections to RX Series exhibits.

The module integrates:

- SeedTools Ransomware History Exhibit,
- SeedTools Encryption Timeline,
- SeedTools Ransomware Family Atlas,
- SeedTools Ransomware Vector Map,
- SeedTools Security Model.

--

# **📊 Section 1 - Behavior Matrix**

The matrix includes 10 ransomware families (RX_001–RX_010) and 12 behavior categories.

---

## **📌 Behavior Categories**

1. **File Encryption**
2. **MBR/MFT Encryption**
3. **Extension Changing**
4. **Creating a Ransom Note**
5. **Data Leaks (Double Extortion)**
6. **Triple Extortion**
7. **Automatic Spreading (Worm)**
8. **Zero-Day Exploits**
9. **RDP Brute-Force**
10. **Credential Theft**
11. **Supply-Chain Attack**

12. **RaaS Automation**

---

# **📘 Behavior Matrix (full table)**

| Family           | File Encryption |  MBR/MFT | Ext |  Note | Leaks | Triple | Worm | 0-day | RDP | Creed | Supply | Auto‑RaaS |
| ---------------- | --------------- | -------- | --- | ----- | ----- | ------ | ---- | ----- | --- | ----- | ------ | --------- |
| **CryptoLocker** | ✔               | ✖       | ✔   | ✔    | ✖     | ✖     | ✖    | ✖    | ✖   | ✖    | ✖      | ✖        |
| **CryptoWall**   | ✔               | ✖       | ✔   | ✔    | ✖     | ✖     | ✖    | ✖    | ✖   | ✖    | ✖      | ✖        |
| **CTB Locker**   | ✔               | ✖       | ✔   | ✔    | ✖     | ✖     | ✖    | ✖    | ✖   | ✖    | ✖      | ✖        |
| **Locky**        | ✔               | ✖       | ✔   | ✔    | ✖     | ✖     | ✖    | ✖    | ✖   | ✖    | ✖      | ✖        |
| **WannaCry**     | ✔               | ✖       | ✔   | ✔    | ✖     | ✖     | ✔    | ✖    | ✖   | ✖    | ✖      | ✖        |
| **NotPetya**     | ✖               | ✔       | ✔   | ✔    | ✖     | ✖     | ✔    | ✖    | ✖   | ✖    | ✔      | ✖        |
| **REvil**        | ✔               | ✖       | ✔   | ✔    | ✔     | ✖     | ✖    | ✖    | ✔   | ✔    | ✖      | ✖        |
| **Conti**        | ✔               | ✖       | ✔   | ✔    | ✔     | ✖     | ✖    | ✖    | ✔   | ✔    | ✖      | ✖        |
| **BlackCat**     | ✔               | ✖       | ✔   | ✔    | ✔     | ✔     | ✖    | ✔    | ✔   | ✔    | ✖      | ✔        |
| **LockBit**      | ✔               | ✖       | ✔   | ✔    | ✔     | ✔     | ✖    | ✔    | ✔   | ✔    | ✖      | ✔        |

Legend:

✔ = behavior occurs
✖ = behavior does not occur
Ext = extension change
Note = ransom note creation

---

# **📚 Section 2 — Behavior Analysis by Epoch**

## **Epoch 1 — RSA Era (2013–2014)**
Families: CryptoLocker, CryptoWall
Features:
- no data leaks,
- no automation,
- classic file encryption,
- spam as the main vector.

--

## **Epoch 2 — ECC & Spam Era (2015–2016)**
Families: CTB Locker, Locky
Features:
- Word macros,
- Necurs botnet,
- deterministic extensions.

---

## **Epoch 3 - Worm & Wiper Era (2017)**
Families: WannaCry, NotPetya
Features:
- automatic spreading,
- MBR/MFT destruction,
- EternalBlue exploit.

--

## **Epoch 4 - RaaS Era (2020–2021)**
Families: REvil, Conti
Features:
- data leaks,
- partner panels,
- credential theft.

--

## **Epoch 5 - Rust & Automation Era (2023–2024)**
Families: BlackCat, LockBit
Features:
- Rust,
- triple extortion,
- RaaS automation,
- zero-day exploits.

---

# **📌 Section 3 — SeedTools Module Relationships**

- SeedTools Ransomware History Exhibit
- SeedTools Encryption Timeline
- SeedTools Ransomware Family Atlas
- SeedTools Ransomware Vector Map
- SeedTools Security Model

---

# ⭐ Summary

SeedTools Ransomware Behavior Matrix v1.0 is:

- a complete ransomware behavior matrix,
- a deterministic analysis module,
- Enterprise Architecture-compliant,
- RX Series-related,

--
