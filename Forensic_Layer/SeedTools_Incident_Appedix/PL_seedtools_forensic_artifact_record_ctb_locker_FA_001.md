# **SeedTools Forensic Artifact Record — CTB Locker (FA‑001)** 
*(v1.0 Enterprise)*

## 🎯 Cel  
FA‑001 dokumentuje **rzadki, historyczny, kompletny incydent ransomware CTB‑Locker**, który zaszyfrował pliki z wielu lat, wielu aplikacji i wielu lokalizacji jednym uderzeniem.  
Artefakt jest wykorzystywany w:

- SeedTools Forensic Analysis  
- SeedTools Deterministic Security Research  
- SeedTools Incident Replay  
- SeedTools Enterprise Documentation  
- SeedTools Security Model Case Studies  

To jest **realny incydent**, nie symulacja — dlatego ma wyjątkową wartość technologiczną.

---

## 🔵 1. Identyfikator artefaktu

```
Artifact ID: FA‑001
Name: CTB Locker Ransomware Disk
Type: Real-World Forensic Artifact
Source: External USB / Local Disk (I:)
Year of Incident: 2015
Status: Preserved (Read‑Only)
```

---

## 🔵 2. Charakterystyka incydentu

CTB‑Locker zaszyfrował:

- zdjęcia z lat **2009–2015**,  
- snapshoty z telefonów,  
- pliki multimedialne,  
- pliki aplikacji (Adobe Reader 11.0),  
- pliki certyfikatów (`CER`, `DER`),  
- pliki PDF,  
- pliki PNG,  
- pliki gier,  
- pliki z pulpitu,  
- pliki z katalogów systemowych.

Rozszerzenia po szyfrowaniu:

```
.pcxypkn
.pcxykpn
.pcxy pkn (wariant)
```

Plik ransom note:

```
Decrypt All Files pcxypkn.TXT
```

---

## 🔵 3. Wartość techniczna artefaktu

FA‑001 jest **unikalny**, ponieważ:

- zawiera pełny incydent ransomware,  
- zachowuje oryginalną strukturę katalogów,  
- zachowuje daty modyfikacji,  
- zachowuje metadane NTFS,  
- zawiera zaszyfrowane pliki aplikacji (Adobe Reader),  
- zawiera zaszyfrowane pliki użytkownika,  
- zawiera zaszyfrowane pliki systemowe,  
- zawiera pliki z wielu lat,  
- zawiera pliki z wielu urządzeń,  
- jest kompletny i nieuszkodzony.

To jest **materiał laboratoryjny**, który pozwala na:

- analizę zachowania CTB‑Locker,  
- analizę deterministycznych wzorców szyfrowania,  
- analizę struktury plików po incydencie,  
- analizę metadanych,  
- analizę rozszerzeń,  
- analizę ransom note,  
- porównanie z innymi rodzinami ransomware.

---

## 🔵 4. Deterministyczne elementy incydentu

CTB‑Locker wykazuje:

- deterministyczny schemat zmiany rozszerzeń,  
- deterministyczny schemat szyfrowania plików,  
- deterministyczny sposób tworzenia ransom note,  
- deterministyczny sposób zachowania struktury katalogów,  
- deterministyczny sposób zachowania dat modyfikacji.

To czyni FA‑001 idealnym artefaktem dla:

- SeedTools Deterministic Security Model,  
- SeedTools Deterministic Test Framework,  
- SeedTools Forensic Replay.

---

## 🔵 5. Struktura katalogów (przykłady)

### 📁 Przykład 1 — zdjęcia użytkownika  

### 📁 Przykład 2 — pliki Adobe Reader  

### 📁 Przykład 3 — snapshoty z telefonów  

---

## 🔵 6. Zasady przechowywania artefaktu

FA‑001 musi być przechowywany:

- **w trybie tylko‑do‑odczytu**,  
- **bez formatowania**,  
- **bez modyfikacji struktury plików**,  
- **bez prób odszyfrowania**,  
- **bez ingerencji w metadane**,  
- **z pełnym zachowaniem oryginalnego stanu**.

To jest **artefakt historyczny**.

---

## 🔵 7. Zasady analizy

Analiza FA‑001 musi być:

- nieinwazyjna,  
- deterministyczna,  
- odtwarzalna,  
- zgodna z SeedTools Security Model,  
- zgodna z SeedTools Forensic Workflow.

---

## 🔵 8. Zasady publikacji

FA‑001 **nie może być publikowany w całości** (zawiera prywatne pliki).  
Można publikować:

- opis incydentu,  
- strukturę katalogów,  
- rozszerzenia,  
- zachowanie ransomware,  
- metadane techniczne,  
- fragmenty ransom note,  
- przykłady zaszyfrowanych nazw plików.

Nie wolno publikować:

- prywatnych zdjęć,  
- prywatnych dokumentów,  
- prywatnych danych osobowych.

---

## ⭐ Podsumowanie

FA‑001 jest:

- rzadkim,  
- kompletnym,  
- historycznym,  
- technicznie wartościowym,  
- deterministycznie analizowalnym  
artefaktem ransomware CTB‑Locker.

---
