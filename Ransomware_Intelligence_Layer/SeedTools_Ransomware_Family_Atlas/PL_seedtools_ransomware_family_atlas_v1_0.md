# **SeedTools Ransomware Family Atlas v1.0**
*(SeedTools Enterprise — moduł mapowania pochodzenia i rodziny oprogramowania ransomware)*

## 🎯 Cel modułu
SeedTools Ransomware Family Atlas v1.0 jest **mapą rodową rodzin ransomware**, przedstawiającą:

- linie rozwojowe (lineage),
- powiązania między rodzinami,
- epoki techniczne (RSA → ECC → AES → Rust),
- modele operacyjne (spam → exploit kits → worm → RaaS → corporate ransomware),
- deterministyczne cechy każdej rodziny,
- powiązania z eksponatami RX Series.

Atlas jest modułem analitycznym, który integruje:

- SeedTools Ransomware History Exhibit,
- SeedTools Encryption Timeline,
- SeedTools Forensic Gallery.

---

# **📚 Sekcja 1 — Główne rodziny ransomware (2013–2024)**

Każda rodzina ma kartę:

```
Rodzina: Nazwa
Epoka: Rok dominacji
Model: Technika działania
Algorytmy: Szyfrowanie
Powiązania: Linie rozwojowe
Eksponat: RX-XXX
```

---

## **CryptoLocker (2013)**
- Epoka: początek ery nowoczesnego ransomware
- Model: asymetryczne szyfrowanie RSA
- Algorytmy: RSA‑2048
- Powiązania: prekursor CryptoWall
- Eksponat: RX_002

---

## **CryptoWall (2014)**
- Epoka: profesjonalizacja szyfrowania
- Model: hybrydowe AES + RSA
- Algorytmy: AES‑256 + RSA‑2048
- Powiązania: następca CryptoLockera
- Eksponat: RX_003

---

## **CTB Locker (2015)**
- Epoka: wprowadzenie ECC
- Model: szyfrowanie plików + zmiana rozszerzeń
- Algorytmy: ECC
- Powiązania: unikalna linia (ECC branch)
- Eksponat: RX_001

---

## **Locky (2016)**
- Epoka: masowe kampanie spamowe
- Model: makra Word + botnet Necurs
- Algorytmy: AES‑128 + RSA‑2048
- Powiązania: linia „spam → makra → botnet”
- Eksponat: RX_004

---

## **WannaCry (2017)**
- Epoka: ransomware‑worm
- Model: exploit EternalBlue
- Algorytmy: AES‑128 + RSA‑2048
- Powiązania: linia „worm branch”
- Eksponat: RX_005

---

## **Petya / NotPetya (2017)**
- Epoka: wipery udające ransomware
- Model: MBR overwrite + MFT destruction
- Algorytmy: Salsa20
- Powiązania: linia „wiper branch”
- Eksponat: RX_006

---

## **REvil / Sodinokibi (2020)**
- Epoka: RaaS (Ransomware‑as‑a‑Service)
- Model: double extortion
- Algorytmy: AES‑256 + RSA‑2048
- Powiązania: linia „modern RaaS branch”
- Eksponat: RX_007

---

## **Conti (2021)**
- Epoka: corporate ransomware
- Model: leak site + wewnętrzna organizacja
- Algorytmy: AES‑256 + RSA‑4096
- Powiązania: linia „corporate branch”
- Eksponat: RX_008

---

## **BlackCat / ALPHV (2023)**
- Epoka: Rust‑based ransomware
- Model: triple extortion
- Algorytmy: AES‑256 + ChaCha20 + RSA‑2048
- Powiązania: linia „Rust branch”
- Eksponat: RX_009

---

## **LockBit (2024)**
- Epoka: automatyczne RaaS
- Model: automation + partner ranking
- Algorytmy: AES‑256 + RSA‑2048
- Powiązania: linia „automated RaaS branch”
- Eksponat: RX_010

---

# **📊 Sekcja 2 — Linie rozwojowe (Lineage Map)**

### **1. RSA Lineage (2013–2016)**
CryptoLocker → CryptoWall → Locky
- Model: asymetryczne szyfrowanie → hybrydowe
- Epoka: wczesna profesjonalizacja

### **2. ECC Lineage (2015)**
CTB Locker
- Model: ECC jako alternatywa dla RSA
- Epoka: eksperymentalna gałąź

### **3. Worm Lineage (2017)**
WannaCry
- Model: exploit → automatyczne rozprzestrzenianie
- Epoka: ransomware‑worm

### **4. Wiper Lineage (2017)**
Petya → NotPetya
- Model: destrukcja danych
- Epoka: wiper masquerade

### **5. RaaS Lineage (2020–2024)**
REvil → Conti → BlackCat → LockBit
- Model: RaaS → corporate → Rust → automation
- Epoka: nowoczesne gangi ransomware

---

# **📘 Sekcja 3 — Powiązania z modułami SeedTools**

- SeedTools Ransomware History Exhibit
- SeedTools Encryption Timeline
- SeedTools Forensic Gallery
- SeedTools Security Model
- SeedTools Enterprise Architecture

---

# ⭐ Podsumowanie

SeedTools Ransomware Family Atlas v1.0 jest:

- pełną mapą rodową rodzin ransomware,
- deterministycznym modułem analitycznym,
- zgodnym z Enterprise Architecture,
- powiązanym z RX Series,

---
