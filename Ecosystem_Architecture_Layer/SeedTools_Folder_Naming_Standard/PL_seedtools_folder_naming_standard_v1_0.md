# ⭐ **SeedTools Folder Naming Standard (v1.0 Ecosystem)**

## 🎯 Cel
SeedTools Folder Naming Standard definiuje **jednolity, deterministyczny, audytowalny** sposób nazywania folderów w repozytoriach SeedTools.
Celem jest:

- pełna spójność,
- pełna przewidywalność,
- pełna czytelność,
- pełna zgodność z SeedTools Repo Standard,
- łatwość audytu,
- łatwość CI/CD,
- łatwość dokumentacji.

---

# 🔵 1. Zasady ogólne

### ✔ Foldery zawsze bez „/” w nazwie
System plików traktuje „/” jako separator ścieżki — nie można go używać w nazwach folderów.

### ✔ Foldery zawsze w PascalCase
Każde słowo zaczyna się wielką literą:

```
SeedTools_Repo_Standard
Rustup_Backup_Workflow_Deterministic_Safe
Deterministic_Build
```

### ✔ Słowa oddzielane podkreślnikiem `_`
Podkreślnik jest czytelny, deterministyczny i zgodny z konwencją SeedTools.

### ✔ Nazwy folderów są opisowe i jednoznaczne
Każdy folder musi jasno wskazywać:

- co zawiera,
- jaki moduł reprezentuje,
- jaki standard lub workflow opisuje.

---

# 🔵 2. Struktura nazwy folderu

Każda nazwa folderu SeedTools składa się z maksymalnie **4 segmentów**:

1. **Kategoria** (SeedTools, Rustup, Deterministic, Target, Docs, PDF)
2. **Zakres** (Build, CI_CD, Audit, Release, Workflow, Guide)
3. **Specyfikacja** (Deterministic, Safe, Standard, Migration)
4. **Język** (opcjonalnie: EN, PL)

### Przykłady:

```
SeedTools_Repo_Standard
Rustup_Backup_Workflow_Deterministic_Safe
Deterministic_Build_Workflow_SeedTools_Standard
SeedTools_Deterministic_CI_CD_Pipeline
Target_Cargo_Registry
```

---

# 🔵 3. Kategoryzacja folderów SeedTools

### **1. SeedTools_***
Foldery zawierające standardy, pipeline’y, modele bezpieczeństwa:

- **SeedTools_Repo_Standard**
- **SeedTools_Deterministic_CI_CD_Pipeline**
- **SeedTools_Audit**
- **SeedTools_Release**
- **SeedTools_Security_Model**

### **2. Rustup_***
Foldery związane z migracją, backupem i odtwarzaniem Rustup:

- **Rustup_Migration_Guide**
- **Rustup_Backup_Workflow_Deterministic_Safe**
- **Rustup_Restore_Workflow_Deterministic_Safe**

### **3. Deterministic_***
Foldery związane z deterministycznymi buildami:

- **Deterministic_Build**
- **Deterministic_Build_Workflow_SeedTools_Standard**

### **4. Target_***
Foldery związane z Cargo registry i target:

- **Target_Cargo_Registry**

### **5. docs/**
Dokumentacja techniczna.

### **6. pdf/**
Wersje PDF dokumentacji.

---

# 🔵 4. Reguły nazewnictwa folderów

### ✔ Reguła 1 — nazwa musi być jednoznaczna
Nie używamy skrótów typu:

```
ST_RS
DB_WS
```

### ✔ Reguła 2 — nazwa musi być deterministyczna
Nie używamy nazw:

```
misc
other
tmp
```

### ✔ Reguła 3 — nazwa musi być audytowalna
Audytor musi wiedzieć, co jest w folderze bez otwierania go.

### ✔ Reguła 4 — nazwa musi być spójna z pozostałymi folderami
Każdy folder musi pasować do reszty repo.

---

# 🔵 5. Przykładowa struktura zgodna ze standardem

Twoja struktura jest **idealna**:

```
├── Deterministic_Build
├── Deterministic_Build_Workflow_SeedTools_Standard
├── docs
├── pdf
├── Rustup_Backup_Workflow_Deterministic_Safe
├── Rustup_Migration_Guide_Safe_Migration_Steps_Added
├── Rustup_Restore_Workflow_Deterministic_Safe
├── SeedTools_Audit
├── SeedTools_Deterministic_CI_CD_Pipeline
├── SeedTools_Release
├── SeedTools_Repo_Standard
├── SeedTools_Rustup_Migration_Guide
└── Target_Cargo_Registry
```

To jest **SeedTools Folder Naming Standard w praktyce**.

---

# ⭐ Podsumowanie — SeedTools Folder Naming Standard

Folder jest zgodny ze standardem SeedTools, jeśli:

- używa PascalCase,
- używa `_` jako separatora,
- nie używa `/` w nazwie,
- jest jednoznaczny,
- jest deterministyczny,
- jest audytowalny,
- pasuje do reszty repo.

To jest **SeedTools Folder Naming Standard v1.0 Ecosystem** — fundament spójności całego ekosystemu.

---
