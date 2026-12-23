# Hi, I'm polear234 👋

I build **Chronospp (Chronos)** — a lightweight scripting language with variable time-travel rollback, transactional recovery, classes, modules, cross-target AOT compilation, a self-developed native compiler, and the **chmm** package manager.

## 📚 Documentation

- **[Chronospp Documentation](https://polear234.github.io/doc/)** — quick start, language guide, packages, AOT, native compiler, CLI reference
- **[Download Chronospp](https://polear234.github.io/chronospp/)** — Windows, Linux and Android builds
- **[Package repository](https://github.com/polear234/chronospp-packages)** — `.chm` packages and `chm.json` package format

## 🚀 Featured projects

- [chronospp](https://github.com/polear234/chronospp) — the language, compiler backends, and tooling
- [chronospp-packages](https://github.com/polear234/chronospp-packages) — official `chmm` package repository (`string`, `json`, `http`, ...)
- [chronospp-studio](https://github.com/polear234/chronospp-studio) — Windows desktop editor for Chronospp
- [chronospp-promo](https://github.com/polear234/chronospp-promo) — introduction video source

## 🧰 Quick example

```chpp
let name = "Chronospp"
print("Hello, " + name)
```

```bash
chpp run hello.chpp
chmm --install string
chpp aot hello.chpp --target linux/amd64 -o hello-linux
```