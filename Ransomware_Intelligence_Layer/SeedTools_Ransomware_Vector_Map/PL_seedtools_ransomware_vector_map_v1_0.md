# **SeedTools Ransomware Vector Map v1.0**  
*(SeedTools Enterprise — moduł mapowania wektorów ataku)*

## 🎯 Cel modułu  
SeedTools Ransomware Vector Map v1.0 jest **mapą wektorów ataku ransomware**, przedstawiającą:

- techniki wejścia do systemu,  
- metody infekcji,  
- kanały dystrybucji,  
- exploity,  
- mechanizmy automatycznego rozprzestrzeniania,  
- powiązania między rodzinami ransomware a ich wektorami,  
- ewolucję wektorów od 2013 do 2024.

Moduł integruje:

- SeedTools Ransomware History Exhibit,  
- SeedTools Encryption Timeline,  
- SeedTools Ransomware Family Atlas,  
- SeedTools Security Model.

---

# **📊 Sekcja 1 — Główne wektory ataku ransomware (2013–2024)**

Każdy wektor ma kartę:

```
Wektor: Nazwa techniki
Rodziny: Ransomware korzystające z techniki
Epoka: Lata dominacji
Mechanizm: Jak działa wektor
Powiązania: RX Series
```

---

## **1. Spam + Załączniki (2013–2016)**  
**Mechanizm:**  
- e‑maile z załącznikami DOC, ZIP, EXE, PDF,  
- socjotechnika (faktury, CV, potwierdzenia płatności),  
- użytkownik uruchamia załącznik → infekcja.

**Rodziny:**  
- CryptoLocker  
- CryptoWall  
- Locky  

**Powiązania:**  
- RX_002  
- RX_003  
- RX_004

---

## **2. Makra Word (2016)**  
**Mechanizm:**  
- dokument DOCX z makrem,  
- użytkownik klika „Enable Content”,  
- makro pobiera ransomware z C2.

**Rodziny:**  
- Locky  

**Powiązania:**  
- RX_004

---

## **3. Exploit Kits (2014–2017)**  
**Mechanizm:**  
- złośliwe reklamy (malvertising),  
- exploit kits (Angler, Neutrino),  
- automatyczne wykorzystanie luk w przeglądarce.

**Rodziny:**  
- CryptoWall  
- Locky  

**Powiązania:**  
- RX_003  
- RX_004

---

## **4. Worm / Exploit EternalBlue (2017)**  
**Mechanizm:**  
- automatyczne rozprzestrzenianie po sieci,  
- wykorzystanie luki SMBv1 (MS17‑010),  
- brak interakcji użytkownika.

**Rodziny:**  
- WannaCry  
- NotPetya  

**Powiązania:**  
- RX_005  
- RX_006

---

## **5. Supply‑Chain Attack (2017)**  
**Mechanizm:**  
- infekcja przez aktualizacje oprogramowania,  
- zainfekowany serwer aktualizacji,  
- automatyczne pobranie malware przez ofiary.

**Rodziny:**  
- NotPetya  

**Powiązania:**  
- RX_006

---

## **6. RDP Brute‑Force (2018–2024)**  
**Mechanizm:**  
- skanowanie internetu,  
- brute‑force haseł RDP,  
- przejęcie serwera,  
- ręczne wdrożenie ransomware.

**Rodziny:**  
- REvil  
- Conti  
- LockBit  

**Powiązania:**  
- RX_007  
- RX_008  
- RX_010

---

## **7. Credential Theft (2020–2024)**  
**Mechanizm:**  
- kradzież haseł (Mimikatz, LSASS dump),  
- przejęcie kont domenowych,  
- wdrożenie ransomware w całej sieci.

**Rodziny:**  
- Conti  
- LockBit  
- BlackCat  

**Powiązania:**  
- RX_008  
- RX_009  
- RX_010

---

## **8. Zero‑Day Exploits (2021–2024)**  
**Mechanizm:**  
- wykorzystanie nieznanych luk,  
- ataki na VPN, firewalle, serwery pocztowe,  
- natychmiastowe przejęcie infrastruktury.

**Rodziny:**  
- BlackCat  
- LockBit  

**Powiązania:**  
- RX_009  
- RX_010

---

## **9. RaaS Automation (2023–2024)**  
**Mechanizm:**  
- automatyczne wdrożenie ransomware,  
- panel dla partnerów,  
- generowanie ransom note,  
- automatyczne szyfrowanie.

**Rodziny:**  
- BlackCat  
- LockBit  

**Powiązania:**  
- RX_009  
- RX_010

---

# **📌 Sekcja 2 — Mapa wektorów według rodzin (Vector Matrix)**

| Rodzina | Główny wektor | Alternatywne wektory |
|--------|---------------|-----------------------|
| **CryptoLocker** | Spam | Załączniki |
| **CryptoWall** | Exploit Kits | Spam |
| **CTB Locker** | Spam | Brak alternatyw |
| **Locky** | Makra Word | Botnet Necurs |
| **WannaCry** | EternalBlue | Worm |
| **NotPetya** | Supply‑Chain | EternalBlue |
| **REvil** | RDP Brute‑Force | Phishing |
| **Conti** | Credential Theft | RDP |
| **BlackCat** | Zero‑Day | RDP, Automation |
| **LockBit** | Automation | RDP, Credential Theft |

---

# **📘 Sekcja 3 — Powiązania z modułami SeedTools**

- SeedTools Ransomware History Exhibit  
- SeedTools Encryption Timeline  
- SeedTools Ransomware Family Atlas  
- SeedTools Security Model  
- SeedTools Forensic Gallery

---

# ⭐ Podsumowanie

SeedTools Ransomware Vector Map v1.0 jest:

- pełną mapą wektorów ataku ransomware,  
- deterministycznym modułem technicznym,  
- zgodnym z Enterprise Architecture,  
- powiązanym z RX Series,  

---
