# pdtest-winapi-2023

> Минималистичный прототип анализа Windows Prefetch для детектирования следов выполнения программ

[![Rust](https://img.shields.io/badge/rust-1.75+-orange.svg)](https://www.rust-lang.org)
[![Platform](https://img.shields.io/badge/platform-Windows-blue.svg)](https://www.microsoft.com/windows)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

## 📋 О проекте

**pdtest** — это экспериментальная утилита для извлечения и анализа данных Windows Prefetch через встроенную утилиту WinPrefetchView. Упрощённая версия cheat-finder для изучения работы с Prefetch и SHA-256 хешированием файлов.

### Основные возможности

- 📋 **Prefetch парсинг** — извлечение истории запусков через WinPrefetchView.exe
- 🔍 **SHA-256 проверка** — сравнение хешей исполняемых файлов
- 🔐 **Встроенные ресурсы** — WinPrefetchView.exe включён в бинарник
- 📊 **CSV обработка** — парсинг табличных данных Prefetch

## 🛠 Архитектура

### Технологический стек

```
┌──────────────────────────────────────┐
│       pdtest-winapi-2023             │
├──────────────────────────────────────┤
│ • WinPrefetchView.exe (встроен)      │
│ • sha256 1.4.0 — хеширование         │
│ • std::fs — работа с файлами         │
│ • std::process — запуск утилиты      │
└──────────────────────────────────────┘
```

### Алгоритм работы

```
1. include_bytes!("WinPrefetchView.exe")
          ↓
2. Запись в C:\ProgramData\WPV.exe
          ↓
3. Запуск с /scomma для экспорта CSV
          ↓
4. Парсинг CSV: имя, путь, дата, запуски
          ↓
5. SHA-256 хеширование файлов
          ↓
6. Сравнение с эталонным хешем
          ↓
7. Вывод результатов / удаление временных файлов
```

## 🚀 Установка и использование

### Требования

- **Windows 10/11** (x86-64)
- **Rust 1.75+**
- **Права администратора** (для доступа к Prefetch)

### Сборка

```bash
cd pdtest-winapi-2023
cargo build --release
```

### Запуск

```bash
# От администратора
./target/release/pdtest.exe
```

**Вывод:**
```
Процессы успешно получены
Парсинг завершен
Начат поиск читов...
Поиск окончен
```

## 💡 Как это работает

### Извлечение Prefetch данных

```rust
// Встраивание утилиты в бинарник
let bytes = include_bytes!("WinPrefetchView.exe");

// Запись во временную директорию
fs::write("C:\\ProgramData\\WPV.exe", bytes)?;

// Экспорт в CSV
Command::new("C:\\ProgramData\\WPV.exe")
    .args(["/scomma", "C:\\ProgramData\\WPV.csv"])
    .spawn()?
    .wait_with_output()?;
```

### Парсинг CSV

```rust
let mut file = File::open("C:\\ProgramData\\WPV.csv")?;
let mut buf: Vec<u8> = Vec::new();
file.read_to_end(&mut buf)?;

let data = std::str::from_utf8_unchecked(&buf).split('\n');

for data_block in data {
    let blocks: Vec<&str> = data_block.split(',').collect();

    if blocks.len() > 7 {
        let file = FileStruct {
            name: blocks[4].to_string(),      // Имя файла
            path: blocks[5].to_string(),      // Полный путь
            usage: blocks[6].to_string(),     // Кол-во запусков
            created: blocks[1].to_string(),   // Дата создания
            last_open: blocks[7].to_string(), // Последний запуск
        };
        files.push(file);
    }
}
```

### Проверка хешей

```rust
const MIDNIGHT_HASH: &str = "1cca1a719239001c829ea564b1e45ca54ddfde4a...";

for file in &files {
    let bytes = fs::read(Path::new(&file.path))?;
    let hash = sha256::digest(&bytes);

    if MIDNIGHT_HASH == hash {
        println!("================================");
        println!("Найдены читы");
        println!("Название файла: {}", file.name);
        println!("Путь: {}", file.path);
        println!("Создан: {}", file.created);
        println!("Запущен последний раз: {}", file.last_open);
        println!("Сколько раз запускался: {}", file.usage);
        println!("================================");
    }
}
```

## 🔬 Технические детали

### Windows Prefetch

**Prefetch** — механизм Windows для ускорения запуска программ через предварительную загрузку.

**Расположение:** `C:\Windows\Prefetch\*.pf`

**Данные:**
- История запусков приложений
- Дата создания и последнего запуска
- Количество запусков
- Загруженные DLL и файлы

### WinPrefetchView

**WinPrefetchView** (NirSoft) — утилита для чтения .pf файлов.

**Командная строка:**
```bash
WinPrefetchView.exe /scomma output.csv
```

**Формат CSV:**
```
Filename,Created Time,Modified Time,File Size,Filename,Full Path,Run Counter,Last Run Time,...
"NOTEPAD.EXE-xxx.pf","01/01/2024 10:30:00","01/02/2024 14:20:00",...
```

### Cleanup

```rust
// Удаление временных файлов
fs::remove_file("C:\\ProgramData\\WPV.exe")?;
fs::remove_file("C:\\ProgramData\\WPV.csv")?;
```

## 📁 Структура проекта

```
pdtest-winapi-2023/
├── src/
│   ├── main.rs              # 95 строк основной логики
│   ├── WinPrefetchView.exe  # Встроенная утилита NirSoft
│   └── speedtest.exe        # (не используется)
├── bins/
│   └── installer_manifest.xml
├── build.rs
└── Cargo.toml
```

## ⚠️ Важные замечания

### Безопасность

- Требует **права администратора**
- Записывает файлы в **C:\ProgramData** (системная директория)
- Встраивает **стороннюю утилиту** в бинарник

### Ограничения

- **Hardcoded хеш** — проверяется только один файл
- **Фиксированные пути** — C:\ProgramData может быть недоступен
- **Prefetch может быть отключён** в системе
- **SHA-256 обход** — изменение одного байта меняет хеш

### Отличия от cheat-finder-old

| Функция | pdtest | cheat-finder-old |
|---------|--------|------------------|
| Prefetch анализ | ✅ | ✅ |
| Steam интеграция | ❌ | ✅ |
| Firewall блокировка | ❌ | ✅ |
| Обфускация хешей | ❌ | ✅ |
| Полное сканирование | ❌ | ✅ |
| Размер кода | 95 строк | 529 строк |

## 📚 Применение

- **Research** — изучение Windows Prefetch
- **Forensics** — анализ запущенных программ
- **Prototyping** — прототип для cheat-finder
- **Education** — понимание работы с CSV и хешированием

## 🧰 Зависимости

| Крейт | Версия | Назначение |
|-------|--------|------------|
| `sha256` | 1.4.0 | SHA-256 хеширование |
| `memexec` | 0.2 | (Не используется в текущей версии) |

```toml
[build-dependencies]
winres = "0.1"  # Windows ресурсы
```

## 🔧 Возможные улучшения

- [ ] Список хешей вместо одного
- [ ] Автоматическое определение системной директории
- [ ] Поддержка чтения .pf файлов напрямую (без WinPrefetchView)
- [ ] Экспорт результатов в JSON
- [ ] Интеграция с Windows Event Log

## 🤝 Автор

**uwu-loli**
GitHub: [@uwu-loli](https://github.com/uwu-loli)

## 📄 Лицензия

MIT License — свободное использование

## ⚠️ Disclaimer

Это архивный экспериментальный проект 2023 года для изучения Windows Prefetch. Прототип более продвинутой системы cheat-finder-old-winapi-2023.

---

**Сделано с 🦀 для изучения форензики Windows**
