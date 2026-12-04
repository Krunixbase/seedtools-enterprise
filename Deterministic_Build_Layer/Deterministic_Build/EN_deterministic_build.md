## 🔥 What does the new *Deterministic Build* section contain?

### **1. Deterministic Environment**
- no dependencies on environment variables,
- no hidden global states,
- no differences between machines.

### **2. Deterministic Toolchain**
- Rustup toolchains must be identical,
- no local patches,
- no custom compilers.

### **3. Deterministic Dependencies**
- `Cargo.lock` is mandatory,
- `cargo fetch` rebuilds dependencies repeatedly,
- no dependencies from Git branches without commit hashes.

### **4. Deterministic Build Steps**
- `cargo clean` → clean environment,
- `cargo fetch` → deterministic dependencies,
- `cargo build` → deterministic artifact.

### **5. Deterministic Reproducibility**
- build on your PC = build on another PC,
- build in CI = local build,
- build in the future = build today.

This is the foundation of SeedTools—and now you have it in your rustup documentation.

--
