# **SeedTools Encryption Timeline v1.0**
*(SeedTools Enterprise — Encryption Evolution Module)*

## 🎯 Cel modułu
SeedTools Encryption Timeline v1.0 jest **chronologiczną osią czasu technik szyfrowania ransomware**, prezentującą ewolucję algorytmów, metod, schematów i strategii stosowanych przez gangi ransomware w latach 2013–2024.

Moduł zapewnia:

- deterministyczną linię czasu szyfrowania,
- jednolity format wpisów,
- powiązania z eksponatami RX Series,
- powiązania z SeedTools Security Model,
- pełną zgodność z Enterprise Architecture.

---

# **📅 Oś czasu szyfrowania (2013–2024)**

---

## **2013 — CryptoLocker**
**Algorytmy:** RSA‑2048
**Model:** asymetryczne szyfrowanie plików
**Charakterystyka:**
- pierwszy globalny ransomware z silnym RSA,
- szyfrowanie plików bez zmiany rozszerzeń,
- brak AES — czyste RSA.
**Powiązania:**
- RX_002 — CryptoLocker
- SeedTools Security Model

---

## **2014 — CryptoWall**
**Algorytmy:** AES‑256 + RSA‑2048
**Model:** hybrydowe szyfrowanie plików
**Charakterystyka:**
- AES do szyfrowania danych,
- RSA do szyfrowania klucza AES,
- profesjonalne kampanie exploit kits.
**Powiązania:**
- RX_003 — CryptoWall

---

## **2015 — CTB Locker**
**Algorytmy:** Elliptic Curve Cryptography (ECC)
**Model:** szyfrowanie plików + zmiana rozszerzeń
**Charakterystyka:**
- ECC zamiast RSA,
- deterministyczne rozszerzenia `.pcxypkn`,
- pełny artefakt FA‑001.
**Powiązania:**
- RX_001 — CTB Locker
- FA_001 — CTB Locker Artifact

---

## **2016 — Locky**
**Algorytmy:** AES‑128 + RSA‑2048
**Model:** makra Word + botnet Necurs
**Charakterystyka:**
- masowe kampanie spamowe,
- rozszerzenia `.locky`, `.zepto`, `.osiris`.
**Powiązania:**
- RX_004 — Locky

---

## **2017 — WannaCry**
**Algorytmy:** AES‑128 + RSA‑2048
**Model:** ransomware‑worm (EternalBlue)
**Charakterystyka:**
- automatyczne rozprzestrzenianie,
- blokowanie systemu,
- brak działającego mechanizmu odszyfrowania.
**Powiązania:**
- RX_005 — WannaCry

---

## **2017 — Petya / NotPetya**
**Algorytmy:** Salsa20 + MBR overwrite
**Model:** wiper udający ransomware
**Charakterystyka:**
- szyfrowanie MBR,
- nadpisywanie MFT,
- brak możliwości odzyskania danych.
**Powiązania:**
- RX_006 — Petya / NotPetya

---

## **2020 — REvil (Sodinokibi)**
**Algorytmy:** AES‑256 + RSA‑2048
**Model:** RaaS + double extortion
**Charakterystyka:**
- panel dla partnerów,
- wycieki danych,
- unikalne ID ofiary.
**Powiązania:**
- RX_007 — REvil

---

## **2021 — Conti**
**Algorytmy:** AES‑256 + RSA‑4096
**Model:** corporate ransomware
**Charakterystyka:**
- potężne RSA‑4096,
- leak site „Conti News”,
- wewnętrzne dokumenty (ContiLeaks).
**Powiązania:**
- RX_008 — Conti

---

## **2023 — BlackCat (ALPHV)**
**Algorytmy:** AES‑256 + ChaCha20 + RSA‑2048
**Model:** Rust-based RaaS
**Charakterystyka:**
- pierwszy ransomware napisany w Rust,
- potrójne wymuszenie,
- modułowa architektura szyfrowania.
**Powiązania:**
- RX_009 — BlackCat

---

## **2024 — LockBit**
**Algorytmy:** AES‑256 + RSA‑2048
**Model:** automatyczne RaaS
**Charakterystyka:**
- automatyczne generowanie ransom note,
- system reputacji partnerów,
- bug bounty program.
**Powiązania:**
- RX_010 — LockBit

---

# ⭐ Podsumowanie

SeedTools Encryption Timeline v1.0 jest:

- pełną osią czasu szyfrowania ransomware,
- deterministycznym modułem wizualnym,
- zgodnym z Enterprise Architecture,
- powiązanym z RX Series,

---
