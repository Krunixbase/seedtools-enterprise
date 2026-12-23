# ⭐ **SeedTools AuditRecord Format Standard (v1.0 Enterprise)**

## 🎯 Cel  
AuditRecord Format Standard definiuje **kanoniczny, deterministyczny, niezmienny i audytowalny** format zapisu audytowego w ekosystemie SeedTools.  
AuditRecord jest podstawowym artefaktem bezpieczeństwa i musi być:

- jednoznaczny,  
- deterministyczny,  
- powtarzalny,  
- zgodny z Security Model,  
- zgodny z Enterprise Architecture,  
- zgodny z Deterministic Test Specification.

---

# 🔵 1. Definicja AuditRecord

AuditRecord to **deterministyczny zapis operacji**, który dokumentuje:

- identyfikator epizodu,  
- hash artefaktu,  
- liczbę udziałów (shares),  
- reprezentację podpisu deterministycznego,  
- status zeroizacji.

AuditRecord jest **dowodem bezpieczeństwa** i musi być identyczny przy każdym uruchomieniu testu deterministycznego.

---

# 🔵 2. Wymagania ogólne

AuditRecord musi:

- mieć stałą strukturę,  
- mieć stałą kolejność pól,  
- być deterministyczny bit‑po‑bicie,  
- nie zawierać danych środowiskowych,  
- nie zawierać danych losowych,  
- nie zawierać danych prywatnych,  
- potwierdzać zeroizację pamięci.

---

# 🔵 3. Kanoniczna struktura AuditRecord

AuditRecord ma **jedyny dopuszczalny format**:

```
AuditRecord {
    episode_id: <string>,
    artifact_hash: <string>,
    share_count: <int>,
    signature_repr: <string>,
    zeroized: <bool>
}
```

Każde pole ma precyzyjne znaczenie:

### **episode_id**
- identyfikator epizodu deterministycznego  
- musi być deterministyczny  
- nie może zależeć od czasu  
- nie może zależeć od środowiska

### **artifact_hash**
- deterministyczny hash artefaktu wejściowego  
- musi być identyczny przy każdym uruchomieniu  
- nie może zawierać danych prywatnych

### **share_count**
- liczba udziałów użytych do podpisu deterministycznego  
- wartość musi być deterministyczna  
- musi odpowiadać strukturze podpisu

### **signature_repr**
- reprezentacja podpisu deterministycznego  
- musi być identyczna przy każdym uruchomieniu  
- musi być zgodna z formatem **Deterministic Signature**

### **zeroized**
- wartość logiczna  
- `true` oznacza, że pamięć została wyzerowana  
- zeroizacja jest obowiązkowa zgodnie z **Security Model**

---

# 🔵 4. Wymagana kolejność pól

Kolejność pól jest **sztywna i niezmienna**:

1. `episode_id`  
2. `artifact_hash`  
3. `share_count`  
4. `signature_repr`  
5. `zeroized`

Zmiana kolejności powoduje:

- utratę deterministyczności,  
- niezgodność z Enterprise Architecture,  
- niezgodność z Audit Pipeline.

---

# 🔵 5. Wymagany format podpisu deterministycznego

Pole `signature_repr` musi zawierać podpis w formacie:

```
sig(<artifact_hash>:<share_id>;<share_value>;...)
```

Przykład:

```
sig(example_artifact_hash:1;A;2;B;)
```

Wymagania:

- separator `;` jest obowiązkowy,  
- kolejność udziałów musi być deterministyczna,  
- wartości muszą być deterministyczne,  
- format musi być identyczny przy każdym uruchomieniu.

---

# 🔵 6. Przykład kanoniczny (z repo)

Twój plik `deterministic_test_output.txt` zawiera **idealny przykład**, który spełnia wszystkie wymagania:

```
AuditRecord {
    episode_id: "episode-001",
    artifact_hash: "example_artifact_hash",
    share_count: 2,
    signature_repr: "sig(example_artifact_hash:1;A;2;B;)",
    zeroized: true
}
```

To jest **wzorzec**, który musi być używany w dokumentacji, testach i audytach.

---

# 🔵 7. Zasady zeroizacji

Pole `zeroized` musi być:

- ustawione na `true` po zakończeniu testu,  
- potwierdzone przez pipeline,  
- zgodne z Security Model,  
- zgodne z Audit Pipeline.

Zeroizacja musi obejmować:

- bufory podpisu,  
- bufory hashy,  
- bufory udziałów,  
- tymczasowe struktury danych.

---

# 🔵 8. Publikacja AuditRecord w repo

AuditRecord musi być publikowany w:

```
SeedTools_Audit_Pipeline/examples/
```

Wymagania:

- tylko przykładowe dane,  
- brak realnych hashy,  
- brak prywatnych artefaktów,  
- pełna zgodność z Security Model.

---

# ⭐ Podsumowanie — AuditRecord Format Standard

Specyfikacja jest kompletna, jeśli:

- AuditRecord ma stałą strukturę,  
- pola są w stałej kolejności,  
- wartości są deterministyczne,  
- podpis jest deterministyczny,  
- zeroizacja jest potwierdzona,  
- wynik jest identyczny przy każdym uruchomieniu,  
- przykład jest opublikowany w repo,  
- dokumentacja jest zgodna z Enterprise Architecture.

---
