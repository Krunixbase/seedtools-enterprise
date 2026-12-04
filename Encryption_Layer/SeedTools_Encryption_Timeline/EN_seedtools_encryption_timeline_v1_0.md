# **SeedTools Encryption Timeline v1.0**
*(SeedTools Enterprise — Encryption Evolution Module)*

## 🎯 Module Purpose
SeedTools Encryption Timeline v1.0 is a chronological timeline of ransomware encryption techniques, presenting the evolution of algorithms, methods, schemes, and strategies used by ransomware gangs from 2013 to 2024.

The module provides:

- a deterministic encryption timeline,
- a uniform entry format,
- links to RX Series exhibits,
- links to the SeedTools Security Model,
- full compliance with the Enterprise Architecture.

---

# **📅 Encryption Timeline (2013–2024)**

---

## **2013 — CryptoLocker**
**Algorithms:** RSA‑2048
**Model:** Asymmetric file encryption
**Features:**
- First global ransomware with strong RSA,
- File encryption without changing extensions,
- No AES — pure RSA.

**Associations:**
- RX_002 — CryptoLocker
- SeedTools Security Model

---

## **2014 — CryptoWall**
**Algorithms:** AES‑256 + RSA‑2048
**Model:** Hybrid file encryption
**Features:**
- AES for data encryption,
- RSA for AES key encryption,
- Professional exploit kit campaigns. **Relations:**
- RX_003 — CryptoWall

---

## **2015 — CTB Locker**
**Algorithms:** Elliptic Curve Cryptography (ECC)
**Model:** File encryption + extension change
**Features:**
- ECC instead of RSA,
- deterministic `.pcxypkn` extensions,
- full FA‑001 artifact.

**Associations:**
- RX_001 — CTB Locker
- FA_001 — CTB Locker Artifact

---

## **2016 — Locky**
**Algorithms:** AES‑128 + RSA‑2048
**Model:** Word macros + Necurs botnet
**Characteristics:**
- Massive spam campaigns,
- `.locky`, `.zepto`, `.osiris` extensions.

**Relations:**
- RX_004 — Locky

---

## **2017 — WannaCry**
**Algorithms:** AES‑128 + RSA‑2048
**Model:** ransomware‑worm (EternalBlue)
**Characteristics:**
- automatic spreading,
- system locking,
- no working decryption mechanism.
**Relations:**
- RX_005 — WannaCry

---

## **2017 — Petya / NotPetya**
**Algorithms:** Salsa20 + MBR overwrite
**Model:** wiper imitating ransomware
**Characteristics:**
- MBR encryption,
- MFT overwriting,
- no data recovery possible.
**Affiliations:**
- RX_006 — Petya / NotPetya

---

## **2020 — REvil (Sodinokibi)**
**Algorithms:** AES‑256 + RSA‑2048
**Model:** RaaS + double extortion
**Features:**
- partner panel,
- data leaks,
- unique victim ID.

**Relations:**
- RX_007 — REvil

---

## **2021 — Conti**
**Algorithms:** AES‑256 + RSA‑4096
**Model:** corporate ransomware
**Characteristics:**
- powerful RSA‑4096,
- leak site "Conti News",
- internal documents (ContiLeaks).

**Relations:**
- RX_008 — Conti

---

## **2023 — BlackCat (ALPHV)**
**Algorithms:** AES‑256 + ChaCha20 + RSA‑2048
**Model:** Rust-based RaaS
**Features:**
- first ransomware written in Rust,
- triple extortion,
- modular encryption architecture.

**Relations:**
- RX_009 — BlackCat

---

## **2024 — LockBit**
**Algorithms:** AES‑256 + RSA‑2048
**Model:** Automatic RaaS
**Features:**
- Automatic ransom note generation,
- Partner reputation system,
- Bug bounty program.

**Relations:**
- RX_010 — LockBit

---

# ⭐ Summary

SeedTools Encryption Timeline v1.0 is:

- a complete ransomware encryption timeline,
- a deterministic visual module,
- Enterprise Architecture compliant,
- RX Series compliant,

---
