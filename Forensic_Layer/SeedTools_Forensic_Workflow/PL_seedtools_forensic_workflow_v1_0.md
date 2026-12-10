# **SeedTools Forensic Workflow (v1.0 Enterprise — PL)**

## 🎯 Cel  
SeedTools Forensic Workflow definiuje **deterministyczny, powtarzalny, bezpieczny i nieinwazyjny** proces analizy artefaktów forensycznych, takich jak FA‑001 (CTB‑Locker).  
Workflow jest zgodny z:

- SeedTools Security Model  
- SeedTools Enterprise Architecture  
- SeedTools Deterministic Test Specification  
- SeedTools AuditRecord Format Standard  

---

# 🔵 1. Zakres workflow

Workflow obejmuje:

- identyfikację artefaktu,  
- przygotowanie środowiska,  
- montowanie nośników,  
- analizę struktury plików,  
- analizę metadanych,  
- analizę zachowania incydentu,  
- dokumentację wyników,  
- zasady bezpieczeństwa,  
- zasady publikacji.

Workflow **nie obejmuje**:

- prób odszyfrowania,  
- ingerencji w pliki,  
- modyfikacji artefaktu,  
- działań destrukcyjnych.

---

# 🔵 2. Deterministyczne zasady analizy

Każda analiza musi być:

- **powtarzalna** — wynik identyczny przy każdym uruchomieniu,  
- **deterministyczna** — brak losowości, brak zależności od czasu,  
- **nieinwazyjna** — brak modyfikacji artefaktu,  
- **bezpieczna** — zgodna z Security Model,  
- **audytowalna** — pełna dokumentacja kroków.

---

# 🔵 3. Etap 1 — Identyfikacja artefaktu

Każdy artefakt musi mieć:

- ID (np. FA‑001),  
- nazwę,  
- typ,  
- źródło,  
- rok incydentu,  
- status (read‑only).

Przykład:

> FA‑001 — CTB Locker Ransomware Disk — 2015 — Read‑Only

---

# 🔵 4. Etap 2 — Przygotowanie środowiska

Środowisko musi być:

- izolowane,  
- bezpieczne,  
- bez dostępu do internetu,  
- bez możliwości zapisu na artefakt,  
- zgodne z SeedTools Security Model.

Minimalne wymagania:

- tryb **read‑only**,  
- brak automatycznego indeksowania,  
- brak antywirusa ingerującego w pliki,  
- brak automatycznych procesów systemowych.

---

# 🔵 5. Etap 3 — Montowanie artefaktu

Artefakt montujemy:

- tylko w trybie **read‑only**,  
- bez automatycznej naprawy systemu plików,  
- bez skanowania,  
- bez defragmentacji,  
- bez zmian metadanych.

---

# 🔵 6. Etap 4 — Analiza struktury plików

Analiza obejmuje:

- katalogi,  
- rozszerzenia,  
- typy plików,  
- daty modyfikacji,  
- zachowanie ransomware.

Przykład z FA‑001:

- pliki z lat 2009–2015,  
- snapshoty telefonów,  
- pliki Adobe Reader,  
- pliki certyfikatów,  
- pliki gier,  
- pliki systemowe.

---

# 🔵 7. Etap 5 — Analiza metadanych

Analiza obejmuje:

- NTFS timestamps,  
- daty utworzenia,  
- daty modyfikacji,  
- daty dostępu,  
- rozmiary plików,  
- zachowanie ransomware względem metadanych.

CTB‑Locker (FA‑001) zachowuje:

- oryginalne daty,  
- oryginalne nazwy plików,  
- oryginalną strukturę katalogów.

---

# 🔵 8. Etap 6 — Analiza zachowania incydentu

Analiza obejmuje:

- sposób szyfrowania,  
- sposób zmiany rozszerzeń,  
- sposób tworzenia ransom note,  
- sposób zachowania struktury katalogów.

Przykład FA‑001:

- rozszerzenia `.pcxypkn`, `.pcxykpn`,  
- plik „Decrypt All Files”,  
- deterministyczny schemat szyfrowania.

---

# 🔵 9. Etap 7 — Dokumentacja wyników

Dokumentacja musi być:

- deterministyczna,  
- powtarzalna,  
- zgodna z SeedTools Documentation Workflow,  
- zgodna z Enterprise Standard.

Dokumentujemy:

- strukturę plików,  
- rozszerzenia,  
- zachowanie ransomware,  
- metadane,  
- przykłady zaszyfrowanych plików,  
- wnioski techniczne.

---

# 🔵 10. Etap 8 — Zasady bezpieczeństwa

Zabronione:

- odszyfrowywanie,  
- modyfikacja plików,  
- zmiana metadanych,  
- publikacja prywatnych danych,  
- publikacja zdjęć,  
- publikacja dokumentów.

Dozwolone:

- publikacja opisów,  
- publikacja struktury katalogów,  
- publikacja rozszerzeń,  
- publikacja zachowania ransomware.

---

# 🔵 11. Etap 9 — Zasady publikacji

Publikujemy:

- opis incydentu,  
- strukturę katalogów,  
- rozszerzenia,  
- zachowanie ransomware,  
- metadane techniczne.

Nie publikujemy:

- prywatnych zdjęć,  
- prywatnych dokumentów,  
- danych osobowych.

---

# ⭐ Podsumowanie

SeedTools Forensic Workflow (v1.0):

- jest deterministyczny,  
- jest powtarzalny,  
- jest bezpieczny,  
- jest nieinwazyjny,  
- jest zgodny z Enterprise Architecture,  
- jest zgodny z Security Model,  
- jest gotowy do użycia w analizie FA‑001.

To jest **SeedTools Forensic Workflow (v1.0 Enterprise)**.

---
