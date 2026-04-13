# Architecture

**Analysis Date:** 2026-04-13

## Pattern Overview

**Overall:** Client-Server with Embedded Translation API

**Key Characteristics:**
- Dual-component architecture: JavaFX desktop client + Python Flask translation API
- Self-contained system: desktop app downloads/manages its own LibreTranslate server
- Real-time screen capture and overlay translation
- OCR-based text extraction from screen regions

## Layers

### Component 1: tradutorDeTela (Java 21 + JavaFX)

**Presentation Layer:**
- Purpose: JavaFX UI for layout management, region selection, translation control
- Location: `tradutorDeTela/src/main/java/com/ismaelSS/layoutManagerView/LayoutManagerView.java`
- Contains: Tab-based UI with control panel and settings
- Depends on: Services Layer
- Used by: JavaFX Application runtime

**Services Layer:**
- Purpose: Core business logic - translation, OCR, screen capture, hotkeys
- Location: `tradutorDeTela/src/main/java/com/ismaelSS/`
- Contains: `TranslateService.java`, `TextExtractor.java`, `ScreenCapture.java`, `HotkeyManager.java`
- Depends on: Translation API client, JNA, Tesseract OCR
- Used by: Presentation Layer, Native Layer

**API Integration Layer:**
- Purpose: Communication with LibreTranslate server
- Location: `tradutorDeTela/src/main/java/com/ismaelSS/translate/TranslateRequisitionAssembler.java`
- Contains: HTTP request assembly for translation
- Depends on: libretranslate-java SDK
- Used by: Services Layer

**Native Integration Layer:**
- Purpose: Windows screen capture, overlay windows, hotkey detection
- Location: `tradutorDeTela/src/main/java/com/ismaelSS/nativewin/`, `tradutorDeTela/src/main/java/com/ismaelSS/layoutManagerView/OverlayWindow.java`
- Contains: JNA bindings, window transparency, global hotkeys
- Depends on: JNA, JNativeHook
- Used by: Services Layer

**Embedded Server Manager:**
- Purpose: Self-install and manage LibreTranslate Python server
- Location: `tradutorDeTela/src/main/java/com/ismaelSS/LibreTranslateManager.java`
- Contains: WinPython download, pip install, server lifecycle
- Depends on: Process management, HTTP client
- Used by: Application startup

---

### Component 2: libretranslate (Python Flask)

**API Layer:**
- Purpose: REST translation API endpoints
- Location: `libretranslate/LibreTranslate/app.py`
- Contains: `/translate`, `/detect`, `/languages`, `/health` endpoints
- Depends on: Flask, Flask-Limiter
- Used by: Java client, external consumers

**Translation Engine Layer:**
- Purpose: Language model loading and translation execution
- Location: `libretranslate/LibreTranslate/language.py`, `libretranslate/LibreTranslate/init.py`
- Contains: Argos Translate integration, language detection
- Depends on: argostranslate, argostranslatefiles
- Used by: API Layer

**Infrastructure Layer:**
- Purpose: Caching, security, rate limiting, storage
- Location: `libretranslate/LibreTranslate/cache.py`, `libretranslate/LibreTranslate/security.py`, `libretranslate/LibreTranslate/flood.py`
- Contains: Redis/cache integration, request validation
- Depends on: Flask-Limiter, various Flask extensions
- Used by: API Layer

**Entry Point:**
- Location: `libretranslate/main.py` → `libretranslate/LibreTranslate/main.py`
- Creates Flask app via `create_app()` factory in `app.py`

---

## Data Flow

**Primary Flow - Screen Translation:**

1. User selects target window and defines OCR regions (JavaFX UI)
2. `ScreenCapture.captureWindowRegion()` uses JNA to capture window content
3. `TextExtractor.extract()` runs Tesseract OCR on captured region
4. `TranslateService.translate()` sends text to LibreTranslate API at `http://localhost:5000/translate`
5. API returns translated text
6. `OverlayWindow` displays translated text as transparent overlay on screen
7. Loop repeats at configurable interval (200ms - 5000ms)

**Embedded Server Startup Flow:**

1. `LibreTranslateManager.start()` checks if server already running
2. If not, downloads WinPython portable Python distribution
3. Installs `libretranslate` pip package
4. Starts server process on port 5000
5. Polls `/languages` endpoint until models loaded
6. UI becomes ready for translation

---

## Key Abstractions

**Layout Management:**
- Purpose: Group and persist OCR regions per application
- Examples: `tradutorDeTela/src/main/java/com/ismaelSS/layouts/Layout.java`, `tradutorDeTela/src/main/java/com/ismaelSS/layouts/Region.java`
- Pattern: Simple POJO with JSON serialization via Jackson

**Language Selection:**
- Purpose: Extended language enum with validation
- Examples: `tradutorDeTela/src/main/java/com/ismaelSS/translate/LanguageExtended.java`
- Pattern: Enum with code mapping and ISO conversion

**Translation Request Assembly:**
- Purpose: Build HTTP requests for LibreTranslate API
- Examples: `tradutorDeTela/src/main/java/com/ismaelSS/translate/TranslateRequisitionAssembler.java`
- Pattern: Static utility class with request building logic

---

## Entry Points

**Desktop App:**
- Location: `tradutorDeTela/src/main/java/com/ismaelSS/Main.java`
- Triggers: JavaFX Application launch (`javafx.application.Application`)
- Responsibilities: Initialize JavaFX stage, setup transparent main window, instantiate services

**Translation Server:**
- Location: `libretranslate/main.py`
- Triggers: `python main.py` or `libretranslate` CLI
- Responsibilities: Initialize Flask app, load language models, start HTTP server (default port 5000)

---

## Error Handling

**Java Client:**
- Translation failures: Return original text, log error to console
- Server unavailable: Graceful degradation, retry on next cycle
- OCR failures: Return empty string, continue capture loop

**Python Server:**
- Validation errors: Return 400 with descriptive message
- Rate limiting: Return 429 with retry-after
- Translation errors: Return 500 with error details
- Uses Flask's abort() for HTTP error responses

---

## Cross-Cutting Concerns

**Logging:**
- Approach: System.out/err in Java, Flask logger in Python
- Java: Direct print to console with prefixes like `[LibreTranslate]`
- Python: Flask's built-in request logging

**Configuration:**
- Approach: JSON files, environment variables
- Java: `preferences.json` for user settings (language, interval)
- Python: CLI arguments + environment variables (port, host, limits)

**Authentication:**
- Approach: Optional API keys (Python), disabled by default
- Java: No auth required (local server)

---

*Architecture analysis: 2026-04-13*