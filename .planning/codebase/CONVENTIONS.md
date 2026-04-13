# Coding Conventions

**Analysis Date:** 2026-04-13

## Overview

This is a dual-component project:
1. **tradutorDeTela/** - Java 21 + JavaFX desktop application for screen translation
2. **libretranslate/** - Python Flask translation API server (LibreTranslate fork)

---

## Java (tradutorDeTela)

### Naming Patterns

**Files:**
- PascalCase for class files: `Main.java`, `TranslateService.java`, `LayoutManagerView.java`
- Descriptive, domain-specific names

**Functions:**
- camelCase: `translate()`, `extract()`, `processText()`, `startLoop()`
- Action handlers with descriptive names: `onQuickCaptureRequested()`, `toggleTranslation()`

**Variables:**
- camelCase: `textExtractor`, `translateService`, `isRunning`, `selectedHwnd`
- Descriptive names in Portuguese/English mix (project in Portuguese, code in English)

**Types:**
- PascalCase: `LanguageExtended`, `Region`, `Layout`, `OverlayWindow`
- Enum values in SCREAMING_SNAKE_CASE in constants, PascalCase in enums

### Code Style

**Formatting:**
- No explicit formatter configured (uses default Eclipse/JavaFX formatting)
- 4-space indentation
- Braces on same line (K&R style)

**Linting:**
- No explicit linter configured for Java

**Imports:**
- Wildcard imports avoided except for JavaFX packages
- Explicit sorting by package depth

```java
import com.ismaelSS.translate.LanguageExtended;
import space.dynomake.libretranslate.Language;
import java.util.HashMap;
import java.util.Map;
```

### Class Design

**Constructors:**
- Default constructors for simple services
- Explicit initialization methods for complex components

**Visibility:**
- Private fields with public getters/setters where needed
- Package-private for internal utilities

**Patterns:**
- Utility classes use private constructor with UnsupportedOperationException:
```java
private TranslateRequisitionAssembler() {
    throw new UnsupportedOperationException("This is a utility class and cannot be instantiated");
}
```

### Error Handling

**Patterns:**
- Generic exception catching with logging:
```java
} catch (Exception e) {
    System.out.println("ERRO TRADUÇÃO: " + e.getMessage());
    return text;
}
```
- e.printStackTrace() for critical errors in non-critical paths
- Return fallback values rather than throwing (graceful degradation)

**Logging:**
- System.out/err for user-facing messages
- Stack traces via e.printStackTrace()

### Module Design

**Location:** `src/main/java/com/ismaelSS/`

**Package Structure:**
- Root: Main application, core services (`Main.java`, `TranslateService.java`)
- Subpackages by feature: `layoutManagerView/`, `translate/`, `layouts/`, `storage/`, `nativewin/`

**Exports:**
- No explicit module system - standard JAR packaging

---

## Python (libretranslate)

### Naming Patterns

**Files:**
- snake_case: `app.py`, `language.py`, `test_api_translate.py`
- Module-prefixed test files: `test_api_*.py`

**Functions:**
- snake_case: `translate()`, `iso2model()`, `detect_languages()`
- Private with underscore prefix: `_()`, `_lazy()`, `_e`

**Variables:**
- snake_case: `source_lang`, `response_json`, `char_limit`
- Double underscore for dunder methods: `__init__()`

**Types/Classes:**
- PascalCase: `Translator`, `Language`, `Detector`
- Constants in SCREAMING_SNAKE_CASE: `DEFAULT_LIMIT`, `API_URL`

### Code Style

**Formatting:**
- Black formatter configured (via pre-commit)
- 4-space indentation
- Single quotes for strings (with double for escaping)

**Linting:**
- pyproject.toml configured with pytest options ignoring:
  - E501 (line too long)
  - A003 (class attribute shadowing builtin)
  - S101 (use of assert detected)
  - T201, T203 (print/pprint allowed)
  - E402 (module-level import not at top)

**Import Organization:**
1. Standard library
2. Third-party packages (Flask, argos-translate)
3. Local packages (libretranslate.*)

```python
import io
import math
import os
import re
import tempfile
import uuid
import sys
import warnings
from datetime import datetime
from functools import wraps
from html import unescape
from timeit import default_timer

import argostranslatefiles
from argostranslatefiles import get_supported_formats
from flask import Blueprint, Flask, Response, abort, jsonify, render_template, request, send_file, url_for, make_response
from flask_babel import Babel

from libretranslate import flood, remove_translated_files, scheduler, secret, security, storage, cache
from libretranslate.language import model2iso, iso2model, detect_languages
```

### Error Handling

**Patterns:**
- Flask abort() with descriptions:
```python
abort(400, description=_("Invalid request: missing %(name)s parameter", name='q'))
```
- Custom exception classes: `SecurityError`, `SuspiciousFileOperationError`

**Logging:**
- print() for errors in development
- Structured logging via Flask/prometrics

### Function Design

**Size:**
- Large functions in app.py (1000+ lines)
- Modular helper functions in language.py, detect.py

**Parameters:**
- Keyword arguments with defaults
- Type hints not consistently used

**Return Values:**
- JSON via jsonify() for API responses

### Module Design

**Location:** `LibreTranslate/`

**Package Structure:**
- Root: `app.py`, `main.py`, `init.py`
- Features: `language.py`, `detect.py`, `security.py`, `cache.py`

**Exports:**
- Standard __init__.py exports

---

## Shared Patterns

### API Communication

**Java (HTTP):**
- Direct HttpURLConnection in `TranslateRequisitionAssembler`
- Form-encoded payloads
- Synchronous calls

**Python (Flask):**
- Blueprint-based routes
- Request/value parsing for form data
- JSON response via jsonify

### Testing Philosophy

**Python (libretranslate):**
- pytest with fixtures (conftest.py)
- Test client for integration tests
- Parameterized test functions
- No mocking framework (tests hit real components)

**Java (tradutorDeTela):**
- No test directory found
- No testing framework configured in pom.xml

---

## Pre-Commit Hooks (Python)

From `.pre-commit-config.yaml`:
- Black formatting
- isort import sorting
- Flake8 linting
- MyPy type checking

Run via: `hatch run fmt` or `pre-commit run --all-files`

---

*Convention analysis: 2026-04-13*