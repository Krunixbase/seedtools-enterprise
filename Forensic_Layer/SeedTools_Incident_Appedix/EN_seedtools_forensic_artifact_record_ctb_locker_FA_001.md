# **SeedTools Forensic Artifact Record - CTB Locker (FA‑001)**
*(v1.0 Enterprise)*

## 🎯 Purpose
FA‑001 documents a rare, historical, complete CTB‑Locker ransomware incident that encrypted files from multiple years, multiple applications, and multiple locations in a single attack.
The artifact is used in:

- SeedTools Forensic Analysis
- SeedTools Deterministic Security Research
- SeedTools Incident Replay
- SeedTools Enterprise Documentation
- SeedTools Security Model Case Studies

This is a **real incident**, not a simulation—therefore, it has exceptional technological value.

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
- phone snapshots,
- multimedia files,
- application files (Adobe Reader 11.0),
- certificate files (`CER`, `DER`),
- PDF files,
- PNG files,
- game files,
- desktop files,
- files from system directories.

Extensions after encryption:

```
.pcxypkn
.pcxykpn
.pcxy pkn (variant)
```

Ransom file note:

```
Decrypt All Files pcxypkn.TXT
```

---

## 🔵 3. Technical value of the artifact

FA‑001 is **unique** because:

- it contains the full ransomware incident,
- it preserves the original directory structure,
- it preserves modification dates,
- it preserves NTFS metadata,
- it contains encrypted application files (Adobe Reader),
- it contains encrypted user files,
- it contains encrypted system files,
- it contains files from many years,
- it contains files from multiple devices,
- it is complete and undamaged.

This is a **lab resource** that allows for:

- analysis of CTB-Locker's behavior,
- analysis of deterministic encryption patterns,
- analysis of the file structure after the incident,
- analysis of metadata,
- analysis of extensions,
- analysis of the ransom note,
- comparison with other ransomware families.

--

## 🔵 4. Deterministic Elements of the Incident

CTB-Locker demonstrates:

- deterministic extension changing pattern,
- deterministic file encryption pattern,
- deterministic method of ransom note creation,
- deterministic method of directory structure preservation,
- deterministic method of modification date preservation.

This makes FA-001 an ideal artifact for:

- SeedTools Deterministic Security Model,
- SeedTools Deterministic Test Framework,
- SeedTools Forensic Replay.

---

## 🔵 5. Directory Structure (Examples)

### 📁 Example 1 — User Photos

### 📁 Example 2 — Adobe Reader Files

### 📁 Example 3 — Phone Snapshots

---

## 🔵 6. Artifact Storage Rules

FA‑001 must be stored:

- **in read-only mode**,
- **without formatting**,
- **without modifying the file structure**,
- **without attempting to decrypt it**,
- **without tampering with the metadata**,
- **without fully preserving its original state**.

This is a **historical artifact**.

---

## 🔵 7. Analysis Rules

The FA‑001 analysis must be:

- non-invasive,
- deterministic,
- reproducible,
- compliant with the SeedTools Security Model,
- compliant with the SeedTools Forensic Workflow.

--

## 🔵 8. Publication Rules

FA‑001 **may not be published in its entirety** (contains private files).

You may publish:

- description of the incident,
- directory structure,
- extensions,
- ransomware behavior,
- technical metadata,
- excerpts from the ransom note,
- examples of encrypted file names.

You may not publish:

- private photos,
- private documents,
- private personal data.

---

## ⭐ Summary

FA‑001 is:

- a rare,
- complete,
- historical,
- technically valuable,
- deterministically analyzable
CTB‑Locker ransomware artifact.

---
