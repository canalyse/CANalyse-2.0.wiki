# CANalyse 2.0 Wiki

> **CANalyse** is a research-grade CAN bus analysis and fuzzing toolkit designed for security researchers, automotive engineers, and professionals working with vehicle networks.

---

## 1. CANalyse Introduction

### 1.1 What is CANalyse?
CANalyse is a command-line and programmatic tool built to inspect, record, replay, fuzz, and analyze CAN bus traffic. It focuses on providing an extensible, safe, and efficient platform for automotive security research and protocol exploration.

### 1.2 Key Goals
- **Safety first**: Focus on controlled experimentation; no destructive defaults.
- **Flexibility**: Support multiple log formats, CAN interfaces, and extensible scripting.
- **Usability**: Provide simple commands, clear output, and integrated telemetry (Telegram).
- **Extensibility**: Modular structure enables adding new protocols, decoders, and analytics.

### 1.3 What CANalyse Doesn’t Do
- It does not attempt to reverse-engineer proprietary ECUs or manufacturer-specific security schemes.
- It does not automatically crack secure gateway systems or bypass factory protections.
- It is not a turnkey vehicle hacking platform; it is a research tool requiring expertise and caution.

---

## 2. Tool Explanation (Technical Breakdown)

### 2.1 Core Architecture
CANalyse is organized into two main components:

- **`Canalyse` core engine** (`canalyse.py`): Contains CAN bus scanning, data import/export, replay, fuzzing, and scripting.
- **`Interface` UI layer** (`canalyse_interface.py`): Provides a simple terminal menu, a built-in REPL, smart scan mode, Telegram integration, and settings management.

### 2.2 Primary Capabilities

#### 2.2.1 CAN Bus Scanning
- Uses `python-can` to interface with CAN adapters (SocketCAN, PCAN, IXXAT, etc.).
- Captures all messages for a user-defined duration.
- Outputs `pandas.DataFrame` for easy post-processing.

#### 2.2.2 Log Import / Export (Multi-format)
- **Supported formats**:
  - `CSV` (spreadsheet)
  - `LOG` (custom CAN log format)
  - `ASC` (Vector ASCII log)
  - `BLF` (Vector binary log)
  - `TRC` (Peak Systems trace)
  - `MF4` (ASAM measurement format)
  - `SQLite` (database)

The tool can read and write these formats interchangeably, enabling interoperability with industry tools.

#### 2.2.3 Replay / Injection
- Replay captured frames directly back onto the bus.
- Supports playing a single message (`playmsg`) or entire capture (`play`).
- Includes safety validation to prevent malformed messages.

#### 2.2.4 Fuzzer
- Generates mutated CAN frames from captured data.
- Offers several mutation strategies (bitflip, byteflip, arithmetic, random).
- Progress bar indicates fuzzing progress.

#### 2.2.5 Scripting REPL
- Built-in command evaluator allows simple scripts like:
  - `x = read("file.asc")`
  - `save(x, "output.blf")`
  - `fuzz(x, 100)`
- Commands are parsed and validated to reduce injection risk.

#### 2.2.6 Smart Scan Mode
- Captures and differentiates “signal” vs. “noise” messages.
- Allows interactive saving and replaying of identified signal frames.

#### 2.2.7 Telegram Integration (Optional)
- Remotely control the tool via Telegram messages.
- Supports command execution, file download, and status messages.
- Requires a valid bot token in `nav.json` settings.

---

## 3. Tool Setup (Installation)

### 3.1 Requirements
- Python **3.8+** (3.12 tested)
- A CAN interface (e.g., USBtin, PCAN, IXXAT, SocketCAN)
- Windows / Linux / macOS (primarily tested on Windows + Linux)

### 3.2 Install from Source (Recommended)

```bash
git clone https://github.com/canalyse/CANalyse-2.0.git
cd CANalyse-2.0
python -m venv .venv
# Activate the venv:
# Windows
.\.venv\Scripts\activate
# Linux/macOS
# source .venv/bin/activate

pip install -U pip
pip install -e .
```

### 3.3 Quick Install (PyPI)

```bash
pip install canalyse
```

> ✅ To verify installation:
> ```bash
> python -c "import canalyse; print(canalyse.__version__)"
> ```

### 3.4 Running CANalyse

#### 3.4.1 Interactive CLI (Menu)
```bash
python -m canalyse_interface
```

#### 3.4.2 Using the Built-in REPL
Run the menu and select **CANalyse IDE**, or directly:

```python
from canalyse import Canalyse
cn = Canalyse("vcan0", "socketcan")
cn.repl("x = read('capture.asc')")
cn.repl("save(x, 'out.blf')")
```

---

## 4. Best Practices & Security

### 4.1 Always Validate Your Setup
- Ensure you have permission to access the CAN bus.
- Verify you are connected to a test harness or isolated vehicle network.

### 4.2 Keep the Tool Updated
This project is actively maintained; new releases may fix security or stability issues.

### 4.3 Use Caution During Replay/Injection
- Sending malformed or dangerous frames can disrupt vehicle systems.
- Always perform tests in a controlled environment.

---

## 5. Contributing
Contributions are welcome! When proposing changes:
- Follow the existing style and validation patterns
- Add tests for new features
- Clearly document new behavior in `manual.txt` and this wiki

---

## 6. Support
If you encounter issues, please provide:
- Python version
- `python -m pip show canalyse`
- Relevant log output
- The exact command you ran

---

*(This document is intended to act as the official CANalyse wiki/guide and is maintained alongside the project code.)*