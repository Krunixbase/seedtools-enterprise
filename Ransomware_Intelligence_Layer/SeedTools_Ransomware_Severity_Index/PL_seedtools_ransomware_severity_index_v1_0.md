# **SeedTools Ransomware Severity Index v1.0**
*(SeedTools Enterprise — moduł oceny stopnia zagrożenia i ryzyka związanego z oprogramowaniem typu ransomware)*

## 🎯 Cel modułu  
SeedTools Ransomware Severity Index v1.0 jest **wskaźnikiem zagrożenia ransomware**, który:

- ocenia poziom ryzyka każdej rodziny ransomware,  
- porównuje destrukcyjność, technikę, wpływ i zachowanie,  
- tworzy jednolity indeks (0–10),  
- integruje dane z Behavior Matrix, Impact Map, Vector Map i Encryption Timeline,  
- zapewnia deterministyczny, powtarzalny model oceny.

Moduł integruje:

- SeedTools Ransomware History Exhibit  
- SeedTools Ransomware Behavior Matrix  
- SeedTools Ransomware Impact Map  
- SeedTools Ransomware Vector Map  
- SeedTools Encryption Timeline

---

# **📊 Sekcja 1 — Model oceny (Severity Model)**

Każda rodzina ransomware jest oceniana w 5 kategoriach:

1. **Destrukcyjność (0–10)**  
2. **Zaawansowanie techniczne (0–10)**  
3. **Zasięg i wpływ (0–10)**  
4. **Trudność usunięcia (0–10)**  
5. **Ryzyko strategiczne (0–10)**  

**Severity Index = średnia z 5 kategorii**

---

# **📘 Sekcja 2 — Severity Index (pełna tabela)**

| Rodzina | Destrukcja | Technika | Wpływ | Usunięcie | Ryzyko | **Severity Index** |
|--------|------------|----------|--------|-----------|--------|---------------------|
| **CryptoLocker** | 6 | 5 | 7 | 5 | 6 | **5.8** |
| **CryptoWall** | 7 | 6 | 7 | 6 | 7 | **6.6** |
| **CTB Locker** | 6 | 7 | 6 | 6 | 6 | **6.2** |
| **Locky** | 7 | 6 | 7 | 6 | 6 | **6.4** |
| **WannaCry** | 9 | 7 | 10 | 8 | 9 | **8.6** |
| **NotPetya** | **10** | 8 | **10** | **10** | **10** | **9.6** |
| **REvil** | 8 | 8 | 9 | 7 | 9 | **8.2** |
| **Conti** | 8 | 9 | 9 | 8 | 9 | **8.6** |
| **BlackCat** | 8 | **10** | 8 | 8 | 9 | **8.6** |
| **LockBit** | 8 | 9 | 9 | 8 | 10 | **8.8** |

---

# **📌 Sekcja 3 — Ranking zagrożeń (Top 5)**

## **1. NotPetya — Severity 9.6**  
Najbardziej destrukcyjny incydent w historii.  
- wiper,  
- destrukcja MBR/MFT,  
- globalne szkody,  
- brak możliwości odzyskania danych.  
Powiązanie: RX_006

## **2. LockBit — Severity 8.8**  
Najbardziej zaawansowany RaaS 2024.  
- automatyzacja,  
- wycieki danych,  
- partner ranking.  
Powiązanie: RX_010

## **3. WannaCry — Severity 8.6**  
Najbardziej destrukcyjny worm.  
- exploit EternalBlue,  
- globalny wpływ na szpitale.  
Powiązanie: RX_005

## **4. Conti — Severity 8.6**  
Najbardziej agresywny gang 2021.  
- corporate ransomware,  
- wycieki danych.  
Powiązanie: RX_008

## **5. BlackCat — Severity 8.6**  
Najbardziej zaawansowany technicznie (Rust).  
- triple extortion,  
- zero‑day exploits.  
Powiązanie: RX_009

---

# **📅 Sekcja 4 — Analiza Severity według epok**

### **Epoka 1 — RSA Era (2013–2014)**  
Severity: 5.8–6.6  
Charakterystyka: klasyczne szyfrowanie, brak wycieków.

### **Epoka 2 — Spam & ECC Era (2015–2016)**  
Severity: 6.2–6.4  
Charakterystyka: masowe kampanie, makra Word.

### **Epoka 3 — Worm & Wiper Era (2017)**  
Severity: 8.6–9.6  
Charakterystyka: największe szkody w historii.

### **Epoka 4 — RaaS Era (2020–2021)**  
Severity: 8.2–8.6  
Charakterystyka: wycieki danych, presja PR.

### **Epoka 5 — Rust & Automation Era (2023–2024)**  
Severity: 8.6–8.8  
Charakterystyka: automatyzacja, triple extortion.

---

# **📘 Sekcja 5 — Powiązania z modułami SeedTools**

- SeedTools Ransomware History Exhibit  
- SeedTools Ransomware Behavior Matrix  
- SeedTools Ransomware Impact Map  
- SeedTools Ransomware Vector Map  
- SeedTools Encryption Timeline

---

# ⭐ Podsumowanie

SeedTools Ransomware Severity Index v1.0 jest:

- pełnym wskaźnikiem zagrożenia ransomware,  
- deterministycznym modułem porównawczym,  
- zgodnym z Enterprise Architecture,  
- powiązanym z RX Series,  

---
