🚀 PrintShop Central Launcher - Technical Specification & Requirements

This document specifies the architecture, functional requirements, and UI design goals for the proposed C# Central Launcher application. The purpose of this project is to replace the manual multi-terminal workflow with a single, production-grade administrative dashboard.

---

## 🎯 1. Project Objectives & Core Vision

The PrintShop Central Launcher is an automation utility designed to abstract the complexities of environment activation, process orchestration, and multi-platform compilation. It provides a non-technical end-user with absolute operational control over the entire system ecosystem via a unified graphical interface.

### Key Value Propositions:
* **Single-Click Automation:** Orchestrates the sequential boot of the Python server and twin frontend environments simultaneously.
* **Aggregated Diagnostics:** Feeds all backend and frontend terminal output streams into an integrated interface view.
* **Process Guardrails:** Implements parent-child process tracking to guarantee absolute resource cleanup upon application exit.

---

## 🛠️ 2. Functional Requirements & Core Architecture

The application will be built using native Windows desktop sub-systems (C# / .NET) to ensure high performance, asynchronous process handling, and zero engine overhead.

### 🔹 Feature 1: Asynchronous Process Orchestration
The control engine must initialize three background child processes concurrently without blocking the main User Interface thread:
1. **Flask Node:** Executes a shell instance, targets the server directory, activates the hidden `.\venv\Scripts\Activate` shell sequence, and runs `python server.py` while redirecting standard output.
2. **Windows Desktop Node:** Invokes the local Flutter binary wrapper with `flutter run -d windows` tracking.
3. **Android Emulator Node:** Boots the assigned local virtualization target using `flutter run -d emulator-5554`.

### 🔹 Feature 2: High-Level System Status Dashboard (The Top-Down View)
The user interface must provide immediate visual confirmation regarding the health of each specific system block. The states are calculated by monitoring active OS process hooks (`Process.HasExited` checks) or network port testing:
* 🟢 **Active / Listening:** The process tree is stable, or the local network socket is verified as open.
* 🔴 **Inactive / Error:** The process failed to initialize, generated a fatal exit code, or the port remains unreachable.

### 🔹 Feature 3: Live Aggregated Log Streams
Rather than hiding operational logs inside separate command prompt windows, the Launcher captures the standard error (`StandardError`) and standard output (`StandardOutput`) streams asynchronously:
* Reads data fragments using thread-safe asynchronous streams.
* Appends incoming text blocks in real-time into a synchronized, readable UI logging dashboard.
* Prepends custom platform tags (`[BACKEND]`, `[DESKTOP]`, `[MOBILE]`) to maintain clarity.

### 🔹 Feature 4: Graceful Cascading Termination (Clean Shutdown)
When the user closes the Launcher dashboard, a strict termination protocol triggers:
* The application traverses the entire active Process Tree spawned during the session.
* It kills all associated child sub-processes forcefully if necessary (`Process.Kill(entireProcessTree: true)`).
* This eliminates orphaned background processes and frees local network port binds (`Port 5000`) completely.

---

## 📐 3. Conceptual Interface Layout Layout (UI Schema)

┌────────────────────────────────────────────────────────────────────────┐
│  🏢 SYSTEM GATEWAY - CENTRAL OPERATIONS LAUNCHER                       │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  [ ▶️ LAUNCH COMPLETE SYSTEM ]             [ 🛑 SHUTDOWN ALL SERVICES ] │
│                                                                        │
├────────────────────────────────────────────────────────────────────────┤
│  📊 System Health & Top-Down Monitoring Status:                         │
│  • Core Flask API Gateway:     [ 🟢 ACTIVE ]  - Port: 5000            │
│  • Administrative Dashboard:   [ 🟢 ACTIVE ]  - PID: 9284             │
│  • Client Mobile Station:      [ 🔴 INACTIVE ] - Device Off            │
├────────────────────────────────────────────────────────────────────────┤
│  📋 Real-Time Aggregated Output Logs Feed:                             │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │ [BACKEND] * Running on http://127.0.0.1:5000 (Press CTRL+C)       │  │
│  │ [DESKTOP] Locale data successfully initialized for 'ar' target.  │  │
│  │ [BACKEND] Incoming API Request: GET /api/orders/pending - 200 OK  │  │
│  │                                                                  │  │
│  └──────────────────────────────────────────────────────────────────┘  │
├────────────────────────────────────────────────────────────────────────┤
│  ⚙️ Local Workspace Configuration Paths:                                │
│  Backend Directory: [ C:\Users\Mounir\Desktop\printshop-local   ] [📁] │
│  Frontend App Path: [ C:\Users\Mounir\Desktop\laidani_print     ] [📁] │
└────────────────────────────────────────────────────────────────────────┘


---

## 📅 4. Development Implementation Roadmap (For Tomorrow)
1. **Phase 1 (UI Setup):** Establish a new C# desktop layout workspace configured with a modern, clean visual canvas.
2. **Phase 2 (Process Management):** Implement the core backend orchestration engine utilizing asynchronous process execution mechanics.
3. **Phase 3 (Stream Integration):** Bind the background text streams directly to the dashboard interface to realize live logging view.