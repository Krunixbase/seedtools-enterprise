# ⭐ **Deterministic Build Workflow (SeedTools Standard)**

## 🎯 Cel
Deterministyczny build oznacza, że **każda kompilacja daje identyczny wynik**, niezależnie od:

- komputera,
- systemu operacyjnego,
- czasu,
- środowiska,
- cache,
- wersji zależności.

To jest fundament SeedTools — i kluczowy element bezpieczeństwa.

---

# 🔵 **1. Deterministic Environment**

Środowisko musi być:

- czyste,
- powtarzalne,
- wolne od globalnych stanów,
- wolne od ukrytych zależności.

### Wymagania:
- identyczny toolchain Rust (`rustup show`)
- brak lokalnych patchy kompilatora
- brak niestandardowych targetów
- brak zmiennych środowiskowych wpływających na build

Sprawdzenie:
```
rustc --version
cargo --version
rustup show active-toolchain
```

---

# 🔵 **2. Deterministic Dependencies**

Zależności muszą być:

- zamrożone,
- jednoznaczne,
- pobierane deterministycznie.

### Wymagania:
- **Cargo.lock jest obowiązkowy**
- brak zależności typu `git = "https://..."` bez commit hash
- brak zależności z gałęzi (`branch = "main"`)
- brak zależności z lokalnych ścieżek (`path = "../lib"`)

Sprawdzenie:
```
cargo tree
```

---

# 🔵 **3. Deterministic Build Steps**

To jest najważniejsza część — pełny workflow SeedTools:

### **Krok 1 — Wyczyść środowisko**
```
cargo clean
```

### **Krok 2 — Pobierz zależności deterministycznie**
```
cargo fetch
```

### **Krok 3 — Zbuduj projekt**
```
cargo build
```

### **Krok 4 — Uruchom projekt**
```
cargo run
```

### **Krok 5 — Zweryfikuj deterministyczność**
Powtórz build na innym komputerze lub w CI.

---

# 🔵 **4. Deterministic Reproducibility**

Build musi być identyczny:

- na Twoim PC,
- na innym PC,
- w CI/CD,
- po migracji Rustup,
- po reinstalacji systemu,
- za rok,
- za pięć lat.

### Test reprodukowalności:
```
cargo clean
cargo fetch
cargo build
cargo run
```

Wynik musi być identyczny jak wcześniej.

---

# 🔵 **5. Deterministic Build Checklist**

Każdy projekt SeedTools musi spełniać:

- **Cargo.lock** obecny
- **rustup toolchain** zamrożony
- **cargo fetch** działa
- **cargo build** daje identyczny wynik
- brak zależności z gałęzi Git
- brak zależności z lokalnych ścieżek
- brak globalnych zmiennych środowiskowych
- brak niestandardowych patchy kompilatora

---

# ⭐ **Podsumowanie — SeedTools Deterministic Build**

Deterministyczny build jest osiągnięty, jeśli:

- środowisko jest czyste,
- toolchain jest identyczny,
- zależności są zamrożone,
- build jest powtarzalny,
- wynik jest identyczny na każdym komputerze.

To jest **SeedTools Deterministic Build Workflow** — czysty, powtarzalny, profesjonalny.

---
