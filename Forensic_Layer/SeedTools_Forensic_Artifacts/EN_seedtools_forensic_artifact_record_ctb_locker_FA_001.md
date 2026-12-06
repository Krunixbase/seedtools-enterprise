# **SeedTools Forensic Artifact Record — CTB Locker (FA‑001)** 
*(v1.0 Enterprise)*

## 🎯 Purpose  
FA‑001 documents a **rare, historical, and complete CTB‑Locker ransomware incident** that encrypted files across multiple years, applications, and directories in a single attack.  
This artifact is used in:

- SeedTools Forensic Analysis  
- SeedTools Deterministic Security Research  
- SeedTools Incident Replay  
- SeedTools Enterprise Documentation  
- SeedTools Security Model Case Studies  

This is a **real-world incident**, not a simulation — which gives it exceptional technological and forensic value.

---

## 🔵 1. Artifact ID

```
Artifact ID: FA‑001
Name: CTB Locker Ransomware Disk
Type: Real-World Forensic Artifact
Source: External USB / Local Disk (I:)
Year of Incident: 2015
Status: Preserved (Read‑Only)
```

---

## 🔵 2. Incident Characteristics

CTB‑Locker encrypted:

- photos from **2009–2015**,  
- mobile phone snapshots,  
- multimedia files,  
- application files (Adobe Reader 11.0),  
- certificate files (`CER`, `DER`),  
- PDF files,  
- PNG files,  
- game-related files,  
- desktop files,  
- files from system directories.

Post‑encryption extensions:

```
.pcxypkn
.pcxykpn
.pcxy pkn (variant)
```

Ransom note file:

```
Decrypt All Files pcxypkn.TXT
```

---

## 🔵 3. Technical Value of the Artifact

FA‑001 is **unique** because:

- it contains a full ransomware incident,  
- it preserves the original directory structure,  
- it preserves modification timestamps,  
- it preserves NTFS metadata,  
- it includes encrypted application files (Adobe Reader),  
- it includes encrypted user files,  
- it includes encrypted system files,  
- it spans multiple years,  
- it spans multiple devices,  
- it is complete and undamaged.

This makes FA‑001 a **laboratory-grade resource** for:

- analyzing CTB‑Locker behavior,  
- analyzing deterministic encryption patterns,  
- analyzing post‑incident file structure,  
- analyzing metadata,  
- analyzing extension patterns,  
- analyzing ransom note structure,  
- comparing CTB‑Locker with other ransomware families.

---

## 🔵 4. Deterministic Elements of the Incident

CTB‑Locker demonstrates:

- deterministic extension transformation,  
- deterministic file encryption pattern,  
- deterministic ransom note creation,  
- deterministic preservation of directory structure,  
- deterministic preservation of modification timestamps.

This makes FA‑001 ideal for:

- SeedTools Deterministic Security Model,  
- SeedTools Deterministic Test Framework,  
- SeedTools Forensic Replay.

---

## 🔵 5. Directory Structure (Examples)

### 📁 Example 1 — User Photos  
*(Encrypted JPG files across multiple years.)*

### 📁 Example 2 — Adobe Reader Files  
*(Encrypted PDF, CER, DER files inside application directories.)*

### 📁 Example 3 — Mobile Phone Snapshots  
*(Encrypted snapshots from various devices and dates.)*

---

## 🔵 6. Artifact Storage Rules

FA‑001 must be stored:

- **in read‑only mode**,  
- **without formatting**,  
- **without modifying the file structure**,  
- **without attempting decryption**,  
- **without altering metadata**,  
- **with full preservation of its original state**.

This is a **historical forensic artifact**.

---

## 🔵 7. Analysis Rules

Analysis of FA‑001 must be:

- non‑invasive,  
- deterministic,  
- reproducible,  
- compliant with the SeedTools Security Model,  
- compliant with the SeedTools Forensic Workflow.

---

## 🔵 8. Publication Rules

FA‑001 **must not be published in full** (contains private data).

Allowed for publication:

- incident description,  
- directory structure overview,  
- extension patterns,  
- ransomware behavior,  
- technical metadata,  
- excerpts from the ransom note,  
- examples of encrypted filenames.

Not allowed for publication:

- private photos,  
- private documents,  
- personal data.

---

## ⭐ Summary

FA‑001 is:

- rare,  
- complete,  
- historical,  
- technically valuable,  
- deterministically analyzable.

This is the **SeedTools Forensic Artifact Record — CTB Locker (FA‑001)**.

---
