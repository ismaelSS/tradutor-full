# Testing Patterns

**Analysis Date:** 2026-04-13

## Overview

This is a dual-component project:
1. **tradutorDeTela/** - Java 21 + JavaFX desktop application for screen translation
2. **libretranslate/** - Python Flask translation API server (LibreTranslate fork)

---

## Python (libretranslate)

### Test Framework

**Runner:**
- pytest >= 7.2.0 (from pyproject.toml [project.optional-dependencies])
- Configured in pyproject.toml:
```toml
[tool.pytest.ini_options]
addopts = [
    "-v",
    "--cov=libretranslate",
    "--color=yes",
    "--cov-report=term-missing",
]
```

**Assertion Library:**
- pytest assertions
- json.loads() for JSON response parsing

**Run Commands:**
```bash
hatch run test              # Run all tests with formatting
pytest {args}          # Run without pre-commit
pytest --cov-report html # HTML coverage report
hatch run cov           # Open coverage report in browser
```

### Test File Organization

**Location:**
- `LibreTranslate/tests/` - Top-level test package
- `test_api/` - API integration tests
- `test_init.py` - App initialization tests

**Naming:**
- `test_*.py` - Test files
- `conftest.py` - Shared fixtures

**Structure:**
```
LibreTranslate/tests/
├── __init__.py
└── test_api/
    ├── __init__.py
    ├── conftest.py
    ├── test_api_translate.py
    ├── test_api_health.py
    ├── test_api_get_languages.py
    ├── test_api_detect_language.py
    ├── test_api_frontend_settings.py
    └── test_api_spec.py
```

### Test Structure

**Suite Organization:**
```python
import pytest

def test_api_translate(client):
    response = client.post("/translate", data={...})
    response_json = json.loads(response.data)
    
    assert "translatedText" in response_json
    assert response.status_code == 200
```

**Patterns:**
- Setup via pytest fixtures in conftest.py
- Test client returned from app fixture
- Direct HTTP calls (no mocking)

### Fixtures and Factories

**conftest.py Pattern:**
```python
@pytest.fixture()
def app():
    sys.argv = ['', '--load-only', 'en,es']
    app = create_app(get_args())
    yield app

@pytest.fixture()
def client(app):
    return app.test_client()
```

**Location:** `LibreTranslate/tests/test_api/conftest.py`

### Coverage

**Requirements:** Not explicitly enforced (no minimum threshold)

**View Coverage:**
```bash
hatch run cov           # Generates HTML report, opens browser
pytest --cov-report html
```

### Test Types

**Integration Tests:**
- Full Flask app via create_app()
- Test client for HTTP requests
- Tests hit actual translation logic

**Unit Tests:**
- Not found - all tests appear to be integration-level

**E2E Tests:**
- Not explicitly separated

### Mocking

**Framework:** None used

**Patterns:**
- No mocking in tests found
- Tests use real app instances
- Languages limited via --load-only flag

### Common Patterns

**Async Testing:** N/A - synchronous only

**Error Testing:**
```python
def test_api_translate_unsupported_language(client):
    response = client.post("/translate", data={
        "q": "Hello",
        "source": "en",
        "target": "zz",  # invalid
        "format": "text"
    })

    response_json = json.loads(response.data)

    assert "error" in response_json
    assert response_json["error"] == "zz is not supported"
    assert response.status_code == 400
```

**Validation:**
- Assert status codes: 200, 400, 403, 405
- Assert response JSON structure
- Assert error messages

---

## Java (tradutorDeTela)

### Test Framework

**Status:** NOT CONFIGURED

**pom.xml Dependencies:**
- No test dependencies found (JUnit, TestNG, etc.)
- No test directory exists at `src/test/java/`

### Test File Organization

**Location:** Not present

**Current State:** No tests written

### Recommendations for Java

If testing is added, expected patterns:

**Framework:**
- JUnit 5 (junit-jupiter)
- AssertJ for assertions

**Location:** `src/test/java/com/ismaelSS/`

**Structure:**
```
src/test/java/com/ismaelSS/
├── translate/
│   └── TranslateServiceTest.java
├── layoutManagerView/
│   └── LayoutManagerViewTest.java
└── storage/
    └── StorageTest.java
```

### Test Patterns (Recommended)

**Unit Test Example:**
```java
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class TranslateServiceTest {
    
    @Test
    void translate_nullText_returnsEmpty() {
        TranslateService service = new TranslateService();
        String result = service.translate(null, LanguageExtended.EN, LanguageExtended.PT);
        assertEquals("", result);
    }
}
```

**Integration Test Example:**
```java
import org.junit.jupiter.api.Test;
import static io.restassured.RestAssured.*;

class TranslateApiIntegrationTest {
    
    @Test
    void translate_validRequest_returnsOk() {
        given()
            .param("q", "Hello")
            .param("source", "en")
            .param("target", "es")
        .when()
            .post("http://localhost:5000/translate")
        .then()
            .statusCode(200)
            .body("translatedText", notNullValue());
    }
}
```

---

## Test Gaps

### tradutorDeTela (Java)

**Missing:**
- No test directory
- No testing framework
- No mocking setup
- No test utilities

**Risk:** HIGH - No regression protection

### libretranslate (Python)

**Present:**
- Integration tests via test client
- Basic API coverage (translate, health, detect, languages)
- Coverage reporting via pytest-cov

**Missing:**
- Unit tests for business logic
- Mocking of external services
- Database/cache mocking
- Test for language loading logic

---

## Quick Reference

### Running Python Tests

```bash
# Inside libretranslate/ directory
hatch run test              # Format + run tests
pytest                      # Run without formatting
pytest LibreTranslate/tests/  # Specific directory
pytest -k translated        # Run tests matching 'translated'
pytest --cov              # With coverage
```

---

*Testing analysis: 2026-04-13*