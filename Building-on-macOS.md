# FIT WebView Bridge — macOS Build Guide (PySide6)

This guide explains how to build **fit-webview-bridge** on macOS and test it against **three Python versions (3.11, 3.12, 3.13)**.

**Why Qt is installed here:** we need the **Qt SDK only for its C/C++ headers at build time**. At **runtime**, all Qt libraries (and the Python bindings) are provided by the **PySide6** and **Shiboken6** wheels, so the application links against those—not against a local Qt SDK installation.  
- [PySide6](https://pypi.org/project/PySide6/)
- [Shiboken6](https://doc.qt.io/qtforpython-6/shiboken6/shibokenmodule.html)

We do this to:
- Verify **ABI compatibility** and catch issues that appear only on a specific Python minor version.
- Produce artifacts (or at least validate the build) for a **wider user base**.
- Keep the code ready for **CI build matrices** and future packaging (wheels).

> The final product is published on PyPI: <https://pypi.org/project/fit-webview-bridge/>

---

## Prerequisites

### 1) Install Xcode (or Command Line Tools)
You need a working C/C++ toolchain on macOS. Without it, **CMake/Ninja won't find a compiler**.

- **Option A (recommended):** Install Xcode from the App Store, then run:
  ```bash
  sudo xcode-select --switch /Applications/Xcode.app/Contents/Developer
  xcodebuild -version
  ```

- **Option B:** Install just the Command Line Tools (CLT):
  ```bash
  xcode-select --install
  ```

If you see errors about missing compilers, confirm the developer path:
```bash
xcode-select -p
```

> If prompted about the Xcode license, accept it:
> ```bash
> sudo xcodebuild -license accept
> ```

### 2) Install CMake and Ninja
Use Homebrew:
```bash
brew install cmake ninja
cmake --version
ninja --version
```
> Ensure `/opt/homebrew/bin` (Apple Silicon) or `/usr/local/bin` (Intel) is in your `PATH`.

---

## Prepare Three Python Environments

> These steps set up **PySide6/Shiboken** for Python 3.11, 3.12, and 3.13.  
> Adjust the exact versions if you need to match a different PySide6 release.

### Python 3.11
```bash
python3.11 -m venv .venv311
source .venv311/bin/activate
pip install --upgrade pip
pip install "pyside6==6.9.3" "shiboken6==6.9.3" "shiboken6-generator==6.9.3"
deactivate
```

### Python 3.12
```bash
python3.12 -m venv .venv312
source .venv312/bin/activate
pip install --upgrade pip
pip install "pyside6==6.9.3" "shiboken6==6.9.3" "shiboken6-generator==6.9.3"
deactivate
```

### Python 3.13
```bash
python3.13 -m venv .venv313
source .venv313/bin/activate
pip install --upgrade pip
pip install "pyside6==6.9.3" "shiboken6==6.9.3" "shiboken6-generator==6.9.3"
deactivate
```

---

## Install Qt (via aqtinstall)

> We’ll use the **3.11** environment to install Qt with `aqtinstall`. You can reuse the same Qt for the other Python versions.

```bash
source .venv311/bin/activate
pip install -U aqtinstall
aqt install-qt mac desktop 6.9.0 clang_64 -O "$PWD/Qt"
deactivate
```

This will place Qt under `./Qt/6.9.0/macos`.

---

## Build and Test (repeat per Python version)

Below is the **build & smoke-test** flow. Start with **Python 3.11**, then repeat the same for **3.12** and **3.13** by switching the virtualenv.

### 1) Build
```bash
# Activate the target Python environment (example: 3.11)
source .venv311/bin/activate

# Tell CMake where Qt is and which Python to use
export Qt6_DIR="$PWD/Qt/6.9.0/macos/lib/cmake/Qt6"
export Python3_EXECUTABLE="$(python -c 'import sys;print(sys.executable)')"

# Clean previous build and configure a fresh one
rm -rf build
cmake -S . \
  -B build \
  -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_OSX_ARCHITECTURES=arm64 \
  -DFITWVB_VENDORIZE=OFF \
  -DQt6_DIR="$Qt6_DIR" \
  -DPython3_EXECUTABLE="$Python3_EXECUTABLE"


# Compile
cmake --build build --parallel
```

> **Note (architecture):** If you are on an Intel Mac, replace `-DCMAKE_OSX_ARCHITECTURES=arm64` with `x86_64`. For universal builds, you can use `arm64;x86_64` (but expect longer build times).

### 2) Smoke test
```bash
export PYTHONPATH="$PWD/build:$PYTHONPATH"
python -c "import wkwebview; print('wkwebview import OK')"

# Done with this Python version
deactivate
```

Now **repeat the exact same steps** for 3.12 and 3.13:
- Activate `.venv312` (or `.venv313`).
- Re-export `Python3_EXECUTABLE` for that interpreter.
- Reconfigure & rebuild with CMake.
- Run the smoke test.

---

## Publishing / Installing from PyPI

The library is published on PyPI: <https://pypi.org/project/fit-webview-bridge/>

To install the published package (end users):
```bash
pip install fit-webview-bridge
```

If you maintain the project and plan to build & upload wheels:
- Keep the **three Python envs** handy for local validation.
- Use a **CI matrix** to produce wheels for multiple Python versions and macOS architectures.
- Validate imports with the same **smoke test** shown above.

---

## Troubleshooting

- **Compiler not found / build errors**  
  Ensure Xcode or CLT is installed and selected:
  ```bash
  xcode-select -p
  xcodebuild -version
  ```

- **Qt not found**  
  Double-check `Qt6_DIR` and that the `Qt/6.9.0/macos/lib/cmake/Qt6` path exists.

- **Wrong Python detected by CMake**  
  Ensure `-DPython3_EXECUTABLE` points to the **active venv**’s interpreter.

- **Architecture mismatch**  
  Align `-DCMAKE_OSX_ARCHITECTURES` with your machine or desired target.


