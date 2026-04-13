# Codebase Structure

**Analysis Date:** 2026-04-13

## Directory Layout

```
tradutorTelafull/
├── tradutorDeTela/                    # Java 21 + JavaFX Desktop App
│   ├── src/main/java/com/ismaelSS/    # Main Java source
│   ├── src/main/resources/           # Styles, static assets
│   └── pom.xml                       # Maven build config
├── libretranslate/                    # Python Flask Translation API
│   ├── LibreTranslate/               # Main Python package
│   ├── main.py                       # Entry point wrapper
│   ├── pyproject.toml                # Python project config
│   └── venv/                         # Python virtual environment
└── .planning/codebase/               # Codebase intelligence
```

## Directory Purposes

### tradutorDeTela/

**`src/main/java/com/ismaelSS/`:**
- Purpose: Main application Java source code
- Contains: All application classes (23 Java files)
- Key files:
  - `Main.java` - JavaFX application entry point
  - `TranslateService.java` - Translation service
  - `LibreTranslateManager.java` - Embedded server manager
  - `LayoutManagerView.java` - Main UI controller

**`src/main/java/com/ismaelSS/layoutManagerView/`:**
- Purpose: UI components and window management
- Contains: `LayoutManagerView.java`, `OverlayWindow.java`

**`src/main/java/com/ismaelSS/translate/`:**
- Purpose: Translation API integration
- Contains: `LanguageExtended.java`, `LanguageValidator.java`, `TranslateRequisitionAssembler.java`

**`src/main/java/com/ismaelSS/layouts/`:**
- Purpose: Layout data models
- Contains: `Layout.java`, `Region.java`

**`src/main/java/com/ismaelSS/storage/`:**
- Purpose: Persistence layer
- Contains: `PreferencesManager.java`, `LayoutStorage.java`

**`src/main/java/com/ismaelSS/nativewin/`:**
- Purpose: Windows native integration
- Contains: `WinOverlayUtil.java`, `WindowHandleUtil.java`

**`src/main/resources/`:**
- Purpose: CSS styles and static resources
- Contains: `styles/dark-theme.css`, `styles/layoutManagerView.css`

**`target/`:**
- Purpose: Maven build output
- Generated: Yes
- Committed: No (in .gitignore)

---

### libretranslate/

**`LibreTranslate/`:**
- Purpose: Main application Python package
- Contains: All server modules (27 Python files)
- Key files:
  - `app.py` - Flask app factory, API endpoints (1356 lines)
  - `main.py` - CLI entry point
  - `init.py` - Boot/initialization
  - `language.py` - Language model management
  - `cache.py`, `flood.py`, `security.py` - Infrastructure

**`LibreTranslate/tests/`:**
- Purpose: Test suite
- Contains: `test_api/` with pytest tests

**`scripts/`:**
- Purpose: Utility scripts
- Contains: `install_models.py`, `healthcheck.py`, etc.

**`templates/`:**
- Purpose: Jinja2 web UI templates
- Contains: `index.html`, `app.js.template`

**`static/`:**
- Purpose: Static web assets
- Contains: `icon.svg`, `favicon.ico`

**`docker/`:**
- Purpose: Docker build files
- Contains: Various Dockerfile variants (root, user, cuda, arm)

---

## Key File Locations

**Entry Points:**
- `tradutorDeTela/src/main/java/com/ismaelSS/Main.java`: JavaFX application entry
- `libretranslate/main.py`: Python server entry

**Configuration:**
- `tradutorDeTela/pom.xml`: Maven/dependencies (Java)
- `tradutorDeTela/preferences.json`: User preferences (created at runtime)
- `tradutorDeTela/layouts.json`: Saved layouts (created at runtime)
- `libretranslate/pyproject.toml`: Python project config
- `libretranslate/docker-compose.yml`: Docker orchestration

**Core Logic:**
- `tradutorDeTela/src/main/java/com/ismaelSS/TranslateService.java`: Translation orchestration
- `tradutorDeTela/src/main/java/com/ismaelSS/TextExtractor.java`: OCR processing
- `tradutorDeTela/src/main/java/com/ismaelSS/ScreenCapture.java`: Window capture
- `libretranslate/LibreTranslate/app.py`: Translation API endpoints
- `libretranslate/LibreTranslate/language.py`: Language model handling

**Testing:**
- `libretranslate/LibreTranslate/tests/`: Python pytest tests
- No Java unit tests detected in current structure

---

## Naming Conventions

**Java Files:**
- Pattern: PascalCase (e.g., `TranslateService.java`, `LayoutManagerView.java`)
- Classes: PascalCase (e.g., `class TranslateService`)

**Java Packages:**
- Pattern: lowercase (e.g., `com.ismaelSS.translate`, `com.ismaelSS.layouts`)

**Python Files:**
- Pattern: snake_case (e.g., `translate_service.py`, `app.py` - main entry uses short name)
- Classes: PascalCase (e.g., `class Flask` subclasses)

**Python Packages:**
- Pattern: lowercase (e.g., `libretranslate`, `flask`)

**Data Files:**
- JSON: lowercase with hyphens (e.g., `preferences.json`, `supportedLanguages.json`)

---

## Where to Add New Code

**New Feature (Java side):**
- Primary code: `tradutorDeTela/src/main/java/com/ismaelSS/`
- Tests: `tradutorDeTela/src/test/java/` (not currently present)

**New UI Component (JavaFX):**
- Implementation: `tradutorDeTela/src/main/java/com/ismaelSS/layoutManagerView/`
- Styles: `tradutorDeTela/src/main/resources/styles/`

**New API Endpoint (Python):**
- Implementation: `libretranslate/LibreTranslate/app.py` (add to blueprint)
- Tests: `libretranslate/LibreTranslate/tests/test_api/`

**New Language Support:**
- Java: Extend `LanguageExtended.java` enum
- Python: Models loaded via Argos Translate (auto-discovered)

**Utility Functions:**
- Java: `tradutorDeTela/src/main/java/com/ismaelSS/` (root package)
- Python: `libretranslate/LibreTranslate/` (appropriate module)

---

## Special Directories

**`.planning/codebase/`:**
- Purpose: GSD codebase intelligence documents
- Generated: Yes (by gsd-map-codebase)
- Committed: Yes

**`tradutorDeTela/target/`:**
- Purpose: Maven compiled classes and artifacts
- Generated: Yes
- Committed: No (in .gitignore)

**`libretranslate/venv/`:**
- Purpose: Python virtual environment with dependencies
- Generated: Yes
- Committed: No (in .gitignore)

**`libretranslate/db/`:**
- Purpose: Runtime database storage (SQLite, Prometheus metrics)
- Generated: Yes
- Committed: No (in .gitignore)

---

*Structure analysis: 2026-04-13*