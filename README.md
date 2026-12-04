# Standoff 2 — IL2CPP Dump

![version](https://img.shields.io/badge/game-1.1.0-orange)
![platform](https://img.shields.io/badge/platform-Android%20arm64-green)
![metadata](https://img.shields.io/badge/metadata-v31-blue)

IL2CPP-дамп Standoff 2 для Android (arm64-v8a), версия игры **1.1.0**.

## Содержимое

| Файл | Описание |
|---|---|
| `dump.cs` | Все типы, поля, методы и их RVA/оффсеты |
| `il2cpp.h` | C-структуры для IDA / Ghidra |
| `script.json` | Адреса методов и метаданных для скриптов IDA / Ghidra |
| `stringliteral.json` | Строковые литералы с адресами |
| `DummyDll/` | Dummy-сборки для dnSpy / ILSpy |
| `.metadata/` | `global-metadata.dat`, `libunity.so` и `profile.json` (раскладка метаданных) |

## Статистика

- **487** сборок
- **36 015** типов
- **29 822** строковых литерала
- Metadata version **31**

## Как использовать

- **IDA / Ghidra:** загрузить `libunity.so`, применить `script.json` и `il2cpp.h`.
- **dnSpy / ILSpy:** открыть нужную сборку из `DummyDll/` (основная логика игры — в `Assembly-CSharp.dll` и `Axlebolt.*`).
- **Поиск:** искать класс или метод в `dump.cs`, рядом указан его RVA.

> Большие файлы хранятся в Git LFS. Перед клонированием поставь [git-lfs](https://git-lfs.com).

---

*Только для образовательных и исследовательских целей. Все права на игру принадлежат Axlebolt.*
