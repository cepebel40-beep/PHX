# PHX

PHX adalah proyek native Android yang dibangun di Termux dengan CMake dan NDK.

## Fitur
- Build lokal di Termux.
- Paket release otomatis.
- ZIP source otomatis.
- Siap push ke GitHub lewat GitHub CLI.

## Struktur
```text
PHX/
├── CMakeLists.txt
├── README.md
├── .gitignore
├── build.sh
├── release.sh
├── pack.sh
└── src/
    └── main.cpp
