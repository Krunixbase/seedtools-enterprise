# ⭐ **SeedTools Folder Naming Standard (v1.0 Ecosystem)**

## 🎯 Purpose
The SeedTools Folder Naming Standard defines a **uniform, deterministic, auditable** way of naming folders in SeedTools repositories.
The goals are:

- full consistency,
- full predictability,
- full readability,
- full compliance with the SeedTools Repo Standard,
- ease of auditing,
- ease of CI/CD,
- ease of documentation.

--

# 🔵 1. General Rules

### ✔ Folders always without "/" in their names

The file system treats "/" as a path separator—it cannot be used in folder names.

### ✔ Folders always in PascalCase
Each word begins with a capital letter:

```
SeedTools_Repo_Standard
Rustup_Backup_Workflow_Deterministic_Safe
Deterministic_Build
```

### ✔ Words separated by an underscore `_`
The underscore is readable, deterministic, and follows the SeedTools convention.

### ✔ Folder names are descriptive and unambiguous.
Each folder must clearly indicate:

- what it contains,
- what module it represents,
- what standard or workflow it describes.

---

# 🔵 2. Folder Name Structure

Each SeedTools folder name consists of a maximum of **4 segments**:

1. **Category** (SeedTools, Rustup, Deterministic, Target, Docs, PDF)

2. **Scope** (Build, CI_CD, Audit, Release, Workflow, Guide)

3. **Specification** (Deterministic, Safe, Standard, Migration)

4. **Language** (optional: EN, PL)

### Examples:

```
SeedTools_Repo_Standard
Rustup_Backup_Workflow_Deterministic_Safe
Deterministic_Build_Workflow_SeedTools_Standard
SeedTools_Deterministic_CI_CD_Pipeline
Target_Cargo_Registry
```

---

# 🔵 3. SeedTools folder categorization

### **1. SeedTools_***
Folders containing standards, pipelines, and security models:

- **SeedTools_Repo_Standard**
- **SeedTools_Deterministic_CI_CD_Pipeline**
- **SeedTools_Audit**
- **SeedTools_Release**
- **SeedTools_Security_Model**

### **2. Rustup_***
Folders related to Rustup migration, backup, and restore:

- **Rustup_Migration_Guide**
- **Rustup_Backup_Workflow_Deterministic_Safe**
- **Rustup_Restore_Workflow_Deterministic_Safe**

### **3. Deterministic_***
Directories related to deterministic builds:

- **Deterministic_Build**
- **Deterministic_Build_Workflow_SeedTools_Standard**

### **4. Target_***
Directories related to the Cargo registry and target:

- **Target_Cargo_Registry**

### **5. docs/**
Technical documentation.

### **6. pdf/**
PDF versions of the documentation.

---

# 🔵 4. Folder Naming Rules

### ✔ Rule 1 — The name must be unambiguous.
Do not use abbreviations like:

```
ST_RS
DB_WS
```

### ✔ Rule 2 — The name must be deterministic.
Do not use names like:

```
misc
other
tmp
```

### ✔ Rule 3 — The name must be auditable.
The auditor must know what's in the folder without opening it.

### ✔ Rule 4 — The name must be consistent with other folders.
Each folder must match the rest of the repo.

---

# 🔵 5. Sample structure compliant with the standard

Your structure is **perfect**:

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

This is the **SeedTools Folder Naming Standard in practice**.

--

# ⭐ Summary — SeedTools Folder Naming Standard

A folder complies with the SeedTools standard if:

- it uses PascalCase,
- it uses `_` as a separator,
- it does not use `/` in its name,
- it is unambiguous,
- it is deterministic,
- it is auditable,
- it matches the rest of the repo.

This is the **SeedTools Folder Naming Standard v1.0 Ecosystem**—the foundation for consistency across the entire ecosystem.

---
