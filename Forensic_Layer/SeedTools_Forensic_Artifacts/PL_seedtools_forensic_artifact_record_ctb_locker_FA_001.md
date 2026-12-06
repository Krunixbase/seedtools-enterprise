# **Rejestr artefaktów kryminalistycznych SeedTools — CTB Locker (FA‑001)**
*(v1.0 Enterprise)*

## 🎯 Cel
FA‑001 dokumentuje **rzadki, historyczny i kompletny incydent ransomware CTB‑Locker**, który zaszyfrował pliki z wielu lat, aplikacje i katalogi w jednym ataku.
Ten artefakt jest używany w:

- Analizie kryminalistycznej SeedTools
- Deterministycznych badaniach bezpieczeństwa SeedTools
- Odtwarzaniu incydentów SeedTools
- Dokumentacji SeedTools Enterprise
- Studiach przypadków modeli bezpieczeństwa SeedTools

To **incydent z rzeczywistego świata**, a nie symulacja — co nadaje mu wyjątkową wartość technologiczną i kryminalistyczną.

---

## 🔵 1. Identyfikator artefaktu

```
Identyfikator artefaktu: FA‑001
Nazwa: Dysk ransomware CTB Locker
Typ: Artefakt do analizy kryminalistycznej
Źródło: Zewnętrzny dysk USB / Dysk lokalny (I:)
Rok incydentu: 2015
Status: Zachowany (tylko do odczytu)
```

---

## 🔵 2. Charakterystyka incydentu

Zaszyfrowane CTB‑Locker:

- zdjęcia z lat **2009–2015**,
- migawki z telefonu komórkowego,
- pliki multimedialne,
- pliki aplikacji (Adobe Reader 11.0),
- pliki certyfikatów (`CER`, `DER`),
- pliki PDF,
- pliki PNG,
- pliki związane z grą,
- pliki pulpitu,
- pliki z katalogów systemowych.

Rozszerzenia po szyfrowaniu:

```
.pcxypkn
.pcxykpn
.pcxy pkn (wariant)
```

Plik z żądaniem okupu:

```
Odszyfruj wszystkie pliki pcxypkn.TXT
```

---

## 🔵 3. Wartość techniczna artefaktu

FA‑001 jest **unikalny**, ponieważ:

- zawiera pełny opis ataku ransomware,
- zachowuje oryginalną strukturę katalogów,
- zachowuje znaczniki czasu modyfikacji,
- zachowuje metadane NTFS,
- zawiera zaszyfrowane pliki aplikacji (Adobe Reader),
- zawiera zaszyfrowane pliki użytkownika,
- zawiera zaszyfrowane pliki systemowe,
- obejmuje wiele lat,
- obejmuje wiele urządzeń,
- jest kompletny i nieuszkodzony.

Dzięki temu FA‑001 jest **zasobem klasy laboratoryjnej** do:

- analizy zachowania CTB‑Lockera,
- analizy deterministycznych wzorców szyfrowania,
- analizy struktury plików po incydencie,
- analizy metadanych,
- analizy wzorców rozszerzeń,
- analizy struktury żądania okupu,
- porównania CTB‑Lockera z innymi rodzinami ransomware.

---

## 🔵 4. Deterministyczne elementy incydentu

CTB‑Locker demonstruje:

- deterministyczną transformację rozszerzeń,
- deterministyczny wzorzec szyfrowania plików,
- deterministyczne tworzenie żądania okupu,
- deterministyczne zachowywanie struktury katalogów,
- deterministyczne zachowywanie znaczników czasu modyfikacji.

Dzięki temu FA‑001 idealnie nadaje się do:

- Deterministycznego Modelu Bezpieczeństwa SeedTools,
- Deterministycznego Frameworku Testowego SeedTools,
- Replaya Dowodowego SeedTools.

---

## 🔵 5. Struktura katalogów (przykłady)

### 📁 Przykład 1 — Zdjęcia użytkowników
*(Zaszyfrowane pliki JPG z wielu lat.)*

### 📁 Przykład 2 — Pliki Adobe Reader
*(Zaszyfrowane pliki PDF, CER, DER w katalogach aplikacji.)*

### 📁 Przykład 3 — Migawki z telefonów komórkowych
*(Zaszyfrowane migawki z różnych urządzeń i dat.)*

---

## 🔵 6. Zasady przechowywania artefaktów

FA‑001 musi być przechowywany:

- **w trybie tylko do odczytu**,
- **bez formatowania**,
- **bez modyfikowania struktury pliku**,
- **bez prób deszyfrowania**,
- **bez zmiany metadanych**,
- **z pełnym zachowaniem jego oryginalny stan**.

To jest **historyczny artefakt kryminalistyczny**.

---

## 🔵 7. Zasady analizy

Analiza FA‑001 musi być:

- nieinwazyjna,
- deterministyczna,
- powtarzalna,
- zgodna z modelem bezpieczeństwa SeedTools,
- zgodna z przepływem pracy SeedTools Forensic Workflow.

---

## 🔵 8. Zasady publikacji

FA‑001 **nie może być publikowany w całości** (zawiera dane prywatne).

Do publikacji dozwolone są:

- opis incydentu,
- przegląd struktury katalogów,
- wzorce rozszerzeń,
- zachowanie ransomware,
- metadane techniczne,
- fragmenty listu z żądaniem okupu,
- przykłady zaszyfrowanych nazw plików.

Niedozwolone do publikacji:

- zdjęcia prywatne,
- dokumenty prywatne,
- dane osobowe.

--

## ⭐ Podsumowanie

FA‑001 jest:

- rzadki,
- kompletny,
- historyczny,
- technicznie wartościowy,
- możliwy do analizy deterministycznej.

To jest **SeedTools Forensic Artifact Record — CTB Locker (FA‑001)**.

--
