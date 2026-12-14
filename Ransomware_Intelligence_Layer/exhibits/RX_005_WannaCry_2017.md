# **RX_005 — WannaCry (2017)**
*(SeedTools Ransomware History Exhibit — v1.0 Enterprise)*

## 🎯 Exhibit Purpose
RX‑005 depicts the **global WannaCry encryption incident of May 2017**, which was the largest and most violent cyberattack in history.
The exhibit demonstrates:

- exploitation of the **EternalBlue (MS17‑010)** vulnerability,
- automatic spread without user intervention,
- file encryption + system lockup,
- mass infections in hospitals, companies, and public institutions,
- deterministic encryption patterns of WannaCry.

WannaCry was the **first ransomware‑worm** to spread like a biological virus—which is why it is the fifth exhibit in the SeedTools Exhibit.

---

## 🔵 1. Exhibit Details

```
Exhibit ID: RX‑005
Name: WannaCry — Global Ransomworm Outbreak
Year: 2017
Family: WannaCry / WCry
Type: Historical Ransomware Incident
Status: Documented (No Artifact Attached)
```

---

## 🔵 2. Ransomware Extensions

WannaCry used the extension:

```
.WNCRY
```

and created additional files:

```
@Please_Read_Me@.txt
00000000.WNCRYT
```

---

## 🔵 3. Ransom Note

Excerpt from the original message:

```
Ooops, your files have been encrypted!

If you see this text, your files are no longer accessible.
You must pay to recover your files.

Features:

- graphical window locking the system,
- timer (deadline),
- Bitcoin payment instructions,
- multilingual messages,
- no contact with the C2 (no key server).

WannaCry was the first ransomware that:

- locked the entire system with a graphical window,
- had no working decryption mechanism,
- was effectively a **wiper**, not ransomware.

--

## 🔵 4. Directory structure after the incident

WannaCry:

- changed file extensions to `.WNCRY`,
- added instruction files,
- encrypted files in place,
- blocked access to the system,
- did not change file names,
- did not change the directory structure.

Examples of encrypted file types:

### 📁 Documents
- DOCX
- XLSX
- PPTX
- PDF

### 📁 Photos
- JPG
- PNG
- BMP

### 📁 Archives
- ZIP
- RAR
- 7Z

### 📁 Application Files
- DB
- PST
- program configurations

---

## 🔵 5. Deterministic Behavior of WannaCry

WannaCry exhibits:

- deterministic AES‑128 + RSA‑2048 encryption scheme,
- deterministic file type selection,
- deterministic ransom note creation,
- deterministic system locking,
- deterministic infection method (EternalBlue).

WannaCry was the first ransomware that:

- used an **NSA exploit (EternalBlue)**,
- spread automatically across the network,
- infected systems without the user having to click,
- caused infrastructure damage (hospitals, factories).

--

## 🔵 6. Technical Metadata

WannaCry:

- preserved file dates,
- preserved file names,
- preserved directory structures,
- encrypted files in place,
- added instruction files to directories.

This makes it **one of the most destructive incidents in history**.

--

## 🔵 7. Exhibit Presentation Rules

### Allowed:
- file type names,
- ransomware extensions,
- ransom note fragments,
- directory structures,
- technical metadata,
- malware behavior.

### Prohibited:
- private photos,
- private documents,
- personal data.

--

## ⭐ Summary

RX‑005 is:

- historical,
- global,
- catastrophic,
- technical,
- deterministic,
- educational,
- crucial for understanding infrastructure threats.

WannaCry is the **fifth exhibit in the SeedTools Ransomware History Exhibit**—after CTB‑Locker (RX‑001), CryptoLocker (RX‑002), CryptoWall (RX‑003), and Locky (RX‑004).

---
