# **RX_006 — Petya / NotPetya (2017)**
*(SeedTools Ransomware History Exhibit — v1.0 Enterprise)*

## 🎯 Exhibit Purpose
RX‑006 presents the **global Petya / NotPetya incident of June 2017**, which was one of the most destructive cyberattacks in history.
The exhibit demonstrates:

- MBR (Master Boot Record) encryption,
- locking the entire system instead of individual files,
- exploiting the EternalBlue vulnerability (like WannaCry),
- spreading via software updates (supply‑chain attack),
- the fact that NotPetya was a **wiper**, not ransomware,
- deterministic data destruction patterns.

Petya/NotPetya was the **most devastating cyberattack of 2017**—which is why it is the sixth exhibit in the SeedTools Exhibit.

--

## 🔵 1. Exhibit Data

```
Exhibit ID: RX‑006
Name: Petya / NotPetya — Global Wiper Attack
Year: 2017
Family: Petya / NotPetya
Type: Historical Ransomware/Wiper Incident
Status: Documented (No Artifact Attached)
```

---

## 🔵 2. Ransomware Extensions

Petya/NotPetya **did not use classic extensions** because:

- it encrypted the MBR,
- it encrypted the disk structure,
- it blocked the system from booting.

However, some variants included the following files:

```
README.TXT
DECRYPT_INSTRUCTIONS.TXT
```

---

## 🔵 3. Ransom note

Excerpt from the original message:

```
If you see this text, your files are no longer accessible.
Your hard drive has been encrypted.
Send $300 worth of Bitcoin to the following address.
```

Characteristics:

- red screen resembling CHKDSK,
- fake "disk repair" message,
- Bitcoin payment instructions,
- no working decryption mechanism.

NotPetya was a **wiper disguised as ransomware** — data recovery was impossible.

---

## 🔵 4. Directory structure after the incident

Petya/NotPetya:

- did not change file extensions,
- did not encrypt individual files,
- encrypted the MBR and MFT (Master File Table),
- blocked access to the entire disk,
- overwrote key system structures.

Examples of effects:

### 📁 System
- unable to start Windows,
- unable to access the disk,
- unable to read files.

### 📁 Data
- files remain visually intact,
- but are **unreadable** due to the destruction of the MFT.

---

## 🔵 5. Deterministic Behavior of Petya/NotPetya

Petya/NotPetya exhibits:

- deterministic MBR encryption scheme,
- deterministic MFT overwriting scheme,
- deterministic system locking scheme,
- deterministic infection scheme (EternalBlue + M.E.Doc),
- deterministic ransom note scheme.

NotPetya was the first ransomware that:

- was a **wiper**, not ransomware,
- destroyed data regardless of payment,
- spread via a **supply chain attack** (M.E.Doc),
- infected companies worldwide within hours.

---

## 🔵 6. Technical Metadata

Petya/NotPetya:

- did not preserve NTFS metadata,
- did not preserve file dates,
- did not preserve directory structures,
- destroyed key file system elements,
- blocked access to the entire disk.

This makes it the **most destructive incident in ransomware history**.

--

## 🔵 7. Exhibit Presentation Rules

### Allowed:
- file type names,
- ransom note fragments,
- description of malware behavior,
- description of data destruction,
- technical metadata.

### Prohibited:
- private photos,
- private documents,
- personal data.

---

## ⭐ Summary

RX‑006 is:

- historical,
- global,
- destructive,
- technical,
- deterministic,
- educational,
- crucial for understanding wipers.

Petya/NotPetya is the **sixth exhibit in the SeedTools Ransomware History Exhibit**—after CTB‑Locker (RX‑001), CryptoLocker (RX‑002), CryptoWall (RX‑003), Locky (RX‑004), and WannaCry (RX‑005).

---
