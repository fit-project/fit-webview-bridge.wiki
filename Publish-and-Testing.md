# Publish and Testing — FIT WebView Bridge

This guide explains how to publish a new release of **fit-webview-bridge** and how to verify it afterwards with local tests across multiple Python versions.

- **PyPI project**: <https://pypi.org/project/fit-webview-bridge/>
- **CI workflow (macOS wheels)**: <https://github.com/fit-project/fit-webview-bridge/blob/main/.github/workflows/wheels-macos.yml>

---

## 1) Overview

Once your changes build and pass locally, **publishing is as simple as creating and pushing a Git tag** that follows **Semantic Versioning**. The CI workflow will build wheels for the supported Python versions and publish them to PyPI automatically.

- **Versioning standard**: <https://semver.org/>
- Typical pre-release examples: `0.1.1a1`, `0.1.1b2`, `0.1.1rc1`

> **Why tags?** The GitHub Actions workflow is configured to **trigger on tags** so you don’t need to run any manual packaging steps on your machine.

---

## 2) Tagging and Publishing

1. Choose your next version according to **Semantic Versioning** (major.minor.patch) and optional pre-release label.
2. Create and push the tag. Example for an alpha pre-release:
   ```bash
   VERSION=0.1.1a5
   git tag -a "v${VERSION}" -m "Release ${VERSION}"
   git push origin "v${VERSION}"
   ```
3. On push, the GitHub workflow will start:
   - **Build a wheel** per supported Python version (see workflow file).
   - **Publish to PyPI** for the pushed tag.

You can watch the progress in the **Actions** tab of the repository.

---

## 3) Post-Publish Verification (Local Tests)

When the publish finishes successfully, it’s useful—especially after big changes—to **test the freshly published package** in clean virtual environments.  
The idea is to:
- Install from **TestPyPI** first (with PyPI as a fallback index for dependencies),
- Import the main symbols,
- Optionally run a **runtime smoke test** using PySide6.

> **Important:** Run these tests **outside** the repository checkout to avoid accidental imports from your local sources.

### 3.1 Create a clean test folder
```bash
mkdir -p /tmp/fit-webview-bridge
cd /tmp/fit-webview-bridge
```

### 3.2 Test with Python 3.11
```bash
python3.11 -m venv .venv311
source .venv311/bin/activate
pip install --upgrade pip

# Replace VERSION with the tag you just published (e.g. 0.1.1a5)
pip install --index-url https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple   fit-webview-bridge==0.1.1a5

python -c "from fit_webview_bridge import SystemWebView; print('OK', SystemWebView)"
deactivate
```

### 3.3 Test with Python 3.12
```bash
python3.12 -m venv .venv312
source .venv312/bin/activate
pip install --upgrade pip

# Replace VERSION with the tag you just published (e.g. 0.1.1a5)
pip install --index-url https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple   fit-webview-bridge==0.1.1a5

python -c "from fit_webview_bridge import SystemWebView; print('OK', SystemWebView)"
deactivate
```

### 3.4 Test with Python 3.13
```bash
python3.13 -m venv .venv313
source .venv313/bin/activate
pip install --upgrade pip

# Replace VERSION with the tag you just published (e.g. 0.1.1a5)
pip install --index-url https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple   fit-webview-bridge==0.1.1a5

python -c "from fit_webview_bridge import SystemWebView; print('OK', SystemWebView)"
deactivate
```

> If the release is **not** uploaded to TestPyPI, you can install directly from PyPI:
> ```bash
> pip install fit-webview-bridge==0.1.1a5
> ```

---

## 4) Optional: Runtime Smoke Test

Create a tiny runtime test that opens a `SystemWebView` and loads a simple page.  
This is useful to verify **runtime linkage** (e.g., Qt libraries), not just imports.

Create `smoke_webview.py`:
```python
from PySide6.QtWidgets import QApplication
from PySide6.QtCore import QTimer
from fit_webview_bridge import SystemWebView

URL = "https://www.facebook.com/reel/574839388710756/"

app = QApplication([])

view = SystemWebView()
view.setMinimumSize(900, 600)
view.load(URL)
view.show()

def on_loaded_ok():
    print("[SMOKE] page loaded:", URL)
    QTimer.singleShot(1500, app.quit)  # exit after a short delay

# If your widget exposes loadFinished(bool), connect it; if not, just quit after a delay
try:
    view.loadFinished.connect(lambda ok: on_loaded_ok() if ok else print("[SMOKE] load failed"))
except Exception:
    QTimer.singleShot(2000, app.quit)

app.exec()
```

Run it for each Python environment:
```bash
source .venv311/bin/activate
python smoke_webview.py
deactivate

source .venv312/bin/activate
python smoke_webview.py
deactivate

source .venv313/bin/activate
python smoke_webview.py
deactivate
```

> **Notes**
> - On Linux in headless CI you may need a virtual display (e.g. `xvfb-run -a python smoke_webview.py`).
> - On Windows, ensure a desktop session is active.
> - This test is intentionally short and non-interactive so it won’t block CI.

---

## 5) Clean Up
```bash
rm -rf /tmp/fit-webview-bridge/
```

---

## 6) Real Integration Test (Optional)
Inside your **fit-web** project (or another consumer), bump the dependency to the newly published version (alpha or final) and verify the application runs **without any local build steps**. This validates that end users can install from PyPI without additional tooling.

