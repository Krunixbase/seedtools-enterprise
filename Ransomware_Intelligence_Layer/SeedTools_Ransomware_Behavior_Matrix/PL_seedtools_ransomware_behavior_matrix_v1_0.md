# **SeedTools Ransomware Behavior Matrix v1.0** 
*(SeedTools Enterprise — moduł analizy behawioralnej)*

## 🎯 Cel modułu  
SeedTools Ransomware Behavior Matrix v1.0 jest **macierzą zachowań ransomware**, przedstawiającą:

- deterministyczne cechy każdej rodziny,  
- techniki szyfrowania,  
- techniki destrukcji,  
- techniki wycieku danych,  
- techniki wymuszenia,  
- techniki rozprzestrzeniania,  
- techniki ukrywania się,  
- techniki komunikacji z C2,  
- powiązania z eksponatami RX Series.

Moduł integruje:

- SeedTools Ransomware History Exhibit,  
- SeedTools Encryption Timeline,  
- SeedTools Ransomware Family Atlas,  
- SeedTools Ransomware Vector Map,  
- SeedTools Security Model.

---

# **📊 Sekcja 1 — Macierz zachowań (Behavior Matrix)**

Macierz obejmuje 10 rodzin ransomware (RX_001–RX_010) i 12 kategorii zachowań.

---

## **📌 Kategorie zachowań**

1. **Szyfrowanie plików**  
2. **Szyfrowanie MBR/MFT**  
3. **Zmiana rozszerzeń**  
4. **Tworzenie ransom note**  
5. **Wycieki danych (double extortion)**  
6. **Potrójne wymuszenie (triple extortion)**  
7. **Automatyczne rozprzestrzenianie (worm)**  
8. **Eksploity zero‑day**  
9. **RDP brute‑force**  
10. **Credential theft**  
11. **Supply‑chain attack**  
12. **Automatyzacja RaaS**

---

# **📘 Behavior Matrix (pełna tabela)**

| Rodzina | Szyfrowanie plików | MBR/MFT | Ext | Note | Wycieki | Triple | Worm | 0‑day | RDP | Cred | Supply | Auto‑RaaS |
|--------|--------------------|---------|------|-------|---------|--------|-------|--------|------|-------|---------|------------|
| **CryptoLocker** | ✔ | ✖ | ✔ | ✔ | ✖ | ✖ | ✖ | ✖ | ✖ | ✖ | ✖ | ✖ |
| **CryptoWall** | ✔ | ✖ | ✔ | ✔ | ✖ | ✖ | ✖ | ✖ | ✖ | ✖ | ✖ | ✖ |
| **CTB Locker** | ✔ | ✖ | ✔ | ✔ | ✖ | ✖ | ✖ | ✖ | ✖ | ✖ | ✖ | ✖ |
| **Locky** | ✔ | ✖ | ✔ | ✔ | ✖ | ✖ | ✖ | ✖ | ✖ | ✖ | ✖ | ✖ |
| **WannaCry** | ✔ | ✖ | ✔ | ✔ | ✖ | ✖ | ✔ | ✖ | ✖ | ✖ | ✖ | ✖ |
| **NotPetya** | ✖ | ✔ | ✔ | ✔ | ✖ | ✖ | ✔ | ✖ | ✖ | ✖ | ✔ | ✖ |
| **REvil** | ✔ | ✖ | ✔ | ✔ | ✔ | ✖ | ✖ | ✖ | ✔ | ✔ | ✖ | ✖ |
| **Conti** | ✔ | ✖ | ✔ | ✔ | ✔ | ✖ | ✖ | ✖ | ✔ | ✔ | ✖ | ✖ |
| **BlackCat** | ✔ | ✖ | ✔ | ✔ | ✔ | ✔ | ✖ | ✔ | ✔ | ✔ | ✖ | ✔ |
| **LockBit** | ✔ | ✖ | ✔ | ✔ | ✔ | ✔ | ✖ | ✔ | ✔ | ✔ | ✖ | ✔ |

Legenda:  
✔ = zachowanie występuje  
✖ = zachowanie nie występuje  
Ext = zmiana rozszerzeń  
Note = tworzenie ransom note  

---

# **📚 Sekcja 2 — Analiza zachowań według epok**

## **Epoka 1 — RSA Era (2013–2014)**  
Rodziny: CryptoLocker, CryptoWall  
Cechy:  
- brak wycieków danych,  
- brak automatyzacji,  
- klasyczne szyfrowanie plików,  
- spam jako główny wektor.

---

## **Epoka 2 — ECC & Spam Era (2015–2016)**  
Rodziny: CTB Locker, Locky  
Cechy:  
- makra Word,  
- botnet Necurs,  
- deterministyczne rozszerzenia.

---

## **Epoka 3 — Worm & Wiper Era (2017)**  
Rodziny: WannaCry, NotPetya  
Cechy:  
- automatyczne rozprzestrzenianie,  
- destrukcja MBR/MFT,  
- exploit EternalBlue.

---

## **Epoka 4 — RaaS Era (2020–2021)**  
Rodziny: REvil, Conti  
Cechy:  
- wycieki danych,  
- panele dla partnerów,  
- credential theft.

---

## **Epoka 5 — Rust & Automation Era (2023–2024)**  
Rodziny: BlackCat, LockBit  
Cechy:  
- Rust,  
- potrójne wymuszenie,  
- automatyzacja RaaS,  
- zero‑day exploits.

---

# **📌 Sekcja 3 — Powiązania z modułami SeedTools**

- SeedTools Ransomware History Exhibit  
- SeedTools Encryption Timeline  
- SeedTools Ransomware Family Atlas  
- SeedTools Ransomware Vector Map  
- SeedTools Security Model

---

# ⭐ Podsumowanie

SeedTools Ransomware Behavior Matrix v1.0 jest:

- pełną macierzą zachowań ransomware,  
- deterministycznym modułem analitycznym,  
- zgodnym z Enterprise Architecture,  
- powiązanym z RX Series,  

---
