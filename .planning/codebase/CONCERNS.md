# Codebase Concerns

**Analysis Date:** 2026-04-13

## Tech Debt

**Hardcoded Tesseract Path:**
- Issue: Tesseract datapath is hardcoded to `C:/Program Files/Tesseract-OCR/tessdata`
- Files: `tradutorDeTela/src/main/java/com/ismaelSS/TextExtractor.java` (line 16)
- Impact: OCR fails on systems where Tesseract is installed in a different location or not installed at all
- Fix approach: Make path configurable via preferences or detect from PATH environment

**Dead Code - ScreenCaptureCopy:**
- Issue: `ScreenCaptureCopy.java` appears to be unused duplicate code with TODO to remove
- Files: `tradutorDeTela/src/main/java/com/ismaelSS/ScreenCaptureCopy.java`
- Impact: Confusion for developers, unnecessary maintenance
- Fix approach: Delete the file

**Hardcoded Translation Server URL:**
- Issue: Translation API URL hardcoded as `http://localhost:5000/translate` in static initializer
- Files: `tradutorDeTela/src/main/java/com/ismaelSS/TranslateService.java` (line 11)
- Impact: Cannot connect to remote LibreTranslate instances
- Fix approach: Make URL configurable

**Unused Imports:**
- Issue: Various unused imports detected in Java files
- Files: `tradutorDeTela/src/main/java/com/ismaelSS/layoutManagerView/LayoutManagerView.java`
- Fix approach: Remove unused imports on save

**Missing Resource Cleanup in TextExtractor:**
- Issue: `preprocess()` and `upscale()` methods defined but never called; `adjustContrast()` defined but commented out
- Files: `tradutorDeTela/src/main/java/com/ismaelSS/TextExtractor.java` (lines 44-166)
- Impact: Dead code increases codebase size and maintenance burden
- Fix approach: Either use these methods or remove them

**Duplicate Code - TextProcessor in Main:**
- Issue: `processText()` method in `Main.java` (lines 47-65) appears to process text but is never called
- Files: `tradutorDeTela/src/main/java/com/ismaelSS/Main.java`
- Impact: Unused functionality
- Fix approach: Either integrate into workflow or remove

## Known Bugs

**Hardcoded Region Offset in ScreenCapture:**
- Issue: Region coordinates have magic number offsets: `region.getX() +10`, `region.getY() -3`, `region.getWidth() -2`
- Files: `tradutorDeTela/src/main/java/com/ismaelSS/ScreenCapture.java` (lines 72-75)
- Trigger: Any region selection
- Workaround: None - captured region will be slightly misaligned
- Fix approach: Investigate why offsets are needed and either fix root cause or make configurable

**Screen Selector Uses Primary Screen Only:**
- Issue: `ScreenSelector` always uses `Screen.getPrimary().getBounds()` for fullscreen overlay
- Files: `tradutorDeTela/src/main/java/com/ismaelSS/ScreenSelector.java` (lines 20-21)
- Trigger: Multi-monitor setups
- Impact: On secondary monitors, selection overlay may be positioned incorrectly
- Fix approach: Determine which screen mouse is on and use that screen's bounds

**Main Class Cache Never Used:**
- Issue: `Main.java` defines a `cache` HashMap (line 21) but it's never populated or read
- Files: `tradutorDeTela/src/main/java/com/ismaelSS/Main.java`
- Impact: Memory allocated for no reason
- Fix approach: Remove unused field

**LibreTranslateManager: Process Not Properly Terminated:**
- Issue: `LibreTranslateManager.stop()` may leave orphaned Python processes if Java crashes
- Files: `tradutorDeTela/src/main/java/com/ismaelSS/LibreTranslateManager.java` (lines 364-378)
- Impact: Zombie processes, port conflicts on restart
- Fix approach: Use shutdown hooks to ensure cleanup

## Security Considerations

**LibreTranslate CORS Allows All Origins:**
- Issue: `Access-Control-Allow-Origin: *` allows any website to make requests to the translation API
- Files: `libretranslate/LibreTranslate/app.py` (line 557)
- Current mitigation: None
- Recommendations: Restrict to known origins if this is a private deployment

**No API Key Required by Default:**
- Issue: LibreTranslate runs without authentication by default (args.api_keys=false)
- Files: `libretranslate/LibreTranslate/default_values.py`
- Current mitigation: Rate limiting available but not enabled by default
- Recommendations: Enable API keys for production deployments

**Hardcoded WinPython Version URL:**
- Issue: Specific WinPython version URL is hardcoded; if release disappears, downloads fail
- Files: `tradutorDeTela/src/main/java/com/ismaelSS/LibreTranslateManager.java` (lines 22-24)
- Risk: Download link becomes 404
- Recommendations: Add fallback URL or version

## Performance Bottlenecks

**OCR Runs on Main Thread Pool:**
- Issue: OCR via Tesseract is CPU-intensive; runs in shared `workerPool` that may saturate
- Files: `tradutorDeTela/src/main/java/com/ismaelSS/layoutManagerView/LayoutManagerView.java` (lines 60-62)
- Cause: All regions processed in parallel can overwhelm the thread pool
- Improvement path: Consider dedicated thread pool for OCR with queue management

**Screen Capture Has No Throttling:**
- Issue: Screen capture runs at fixed interval (default 1000ms) regardless of actual changes
- Files: `tradutorDeTela/src/main/java/com/ismaelSS/layoutManagerView/LayoutManagerView.java` (line 253)
- Cause: No diff detection between captures
- Improvement path: Add content-change detection to skip unnecessary OCR

**Large In-Memory Downloads:**
- Issue: WinPython zip download uses unbounded buffer; files can be several hundred MB
- Files: `tradutorDeTela/src/main/java/com/ismaelSS/LibreTranslateManager.java` (lines 124-150)
- Cause: No streaming or progress cancellation
- Improvement path: Add cancel button and streaming with progress

## Fragile Areas

**JNA Window Handle Conversion:**
- Files: `tradutorDeTela/src/main/java/com/ismaelSS/nativewin/WindowHandleUtil.java`, `tradutorDeTela/src/main/java/com/ismaelSS/ScreenCapture.java`
- Why fragile: Platform-specific JNA calls can fail silently or crash if HWND is invalid
- Safe modification: Always validate HWND != 0 before native calls
- Test coverage: No unit tests for native interop

**LibreTranslateManager Version Detection:**
- Files: `tradutorDeTela/src/main/java/com/ismaelSS/LibreTranslateManager.java`
- Why fragile: Checks for running server via `/languages` endpoint - may give false positive if another app uses port 5000
- Safe modification: Add more specific health check or use different port
- Test coverage: None

**Preferences File Location:**
- Files: `tradutorDeTela/src/main/java/com/ismaelSS/storage/PreferencesManager.java` (line 45)
- Why fragile: Saved to current working directory (`new File(FILE)`) - not in user home or app data
- Impact: Different behavior depending on how app is launched (double-click vs command line)
- Fix approach: Use `System.getProperty("user.home")` or similar

## Scaling Limits

**JavaFX UI Thread Constraint:**
- Current capacity: Single primary stage, overlay windows limited by OS window management
- Limit: One translation session at a time (one target window)
- Scaling path: Not designed for multi-window parallel translation

**LibreTranslate Thread Limit:**
- Current capacity: `--threads 1` hardcoded in LibreTranslateManager
- Limit: Single-threaded translation server
- Scaling path: Allow configurable thread count, consider multiple server instances

## Dependencies at Risk

**Tesseract OCR - External Binary:**
- Risk: Requires separate installation at hardcoded path
- Impact: Application fails completely if Tesseract not found
- Migration plan: Bundle Tesseract or use pure Java OCR alternative (Tess4J with bundled data)

**WinPython - Download Dependency:**
- Risk: External download of ~500MB can fail or be slow
- Impact: First-run experience slow, download failures block usage
- Migration plan: Consider embedding or using system Python if available

**LibreTranslate v1.9.1:**
- Risk: Older version may have unpatched security vulnerabilities
- Impact: Network-accessible translation API
- Migration plan: Update to latest version

## Missing Critical Features

**Error Handling UI:**
- Problem: Translation errors print to console only; user has no feedback in UI
- Blocks: User cannot diagnose why translation stopped working

**Logging System:**
- Problem: No structured logging; System.out.println scattered throughout
- Blocks: Debugging production issues, monitoring health

**Configuration UI:**
- Problem: Only basic settings in UI; Tesseract path, server URL not configurable
- Blocks: Non-technical users on custom installations

## Test Coverage Gaps

**No Unit Tests:**
- What's not tested: All Java components lack unit tests
- Files: Entire `tradutorDeTela/src/main/java/` directory
- Risk: Regression undetected, refactoring risky
- Priority: High

**No Integration Tests:**
- What's not tested: Java-to-Python communication, screen capture pipeline
- Files: `LibreTranslateManager`, `ScreenCapture`, `TextExtractor`
- Risk: Integration failures go unnoticed
- Priority: High

**No Tests in LibreTranslate:**
- What's not tested: Modified LibreTranslate instance (tests exist in repo but not integrated here)
- Files: `libretranslate/LibreTranslate/tests/`
- Risk: Custom changes may break existing functionality
- Priority: Medium

---

*Concerns audit: 2026-04-13*