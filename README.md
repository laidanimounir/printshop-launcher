Markdown
# 🏢 PrintShop Integrated System - Current Architecture & Manual Run Guide

This document provides a highly detailed specification of the current multi-platform print shop system. It covers the localized system architecture, the structural components, data flow mechanics, and the comprehensive manual execution workflow.

---

## 📐 1. System Architecture & High-Level Overview

The system is engineered as a fully synchronized, localized network ecosystem designed to handle high-throughput digital printing operations within a local shop environment. It eliminates dependencies on external cloud hosting by turning a local machine into a centralized hub that securely bridges customer submissions with operator management.

┌────────────────────────────────────────────────────────────────────────┐
│                        [ Local Machine / Server ]                      │
│                                                                        │
│                      ┌──────────────────────────┐                      │
│                      │   Flask Backend Server   │                      │
│                      │     (Python 3.11+)       │                      │
│                      └─────────────┬────────────┘                      │
│                                    │                                   │
│            ┌───────────────────────┴───────────────────────┐           │
│            ▼                                               ▼           │
│ ┌─────────────────────┐                         ┌────────────────────┐ │
│ │  Android Client App │                         │ Windows Worker App │ │
│ │  (Flutter Mobile)   │                         │ (Flutter Desktop)  │ │
│ └─────────────────────┘                         └────────────────────┘ │
└────────────────────────────────────────────────────────────────────────┘


### 🔹 Architectural Components Breakdown

1. **Central API Gateway & Backend (Flask Server):**
   * **Role:** Acts as the single point of truth and core orchestrator of the entire ecosystem.
   * **Core Mechanics:** Manages an isolated Python virtual environment (`venv`). It exposes strict REST API endpoints for authentication, order creation, file streaming, and status polling. 
   * **Security & Stability:** Equipped with explicit Cross-Origin Resource Sharing (CORS) configurations to allow safe communication across different local ports and network interfaces. Sessions are structured to allow stateful worker interactions without blocking high-volume file transfers.

2. **Customer Station Terminal (Flutter Android Application):**
   * **Role:** Front-facing interface dedicated to client-side order configurations.
   * **Core Mechanics:** Built using Flutter and upgraded to the modern V2 Android Embedding architecture. This system manages large-scale document selection (via updated file picker channels) and transmits print specifications (such as binding options, coloring, and custom auto-pagination arrays) safely to the local backend.
   * **Platform Specifics:** Operates within a dedicated Android x86_64 virtualization layer (Emulator) and contains platform-gated execution blocks to prevent desktop-specific packages from compiling during its runtime.

3. **Operator & Cashier Dashboard (Flutter Windows Desktop Application):**
   * **Role:** Internal administrative control panel used by shop employees to process orders and manage financial transactions.
   * **Core Mechanics:** Native Windows application compiled to interface directly with the local system architecture. It handles asynchronous data streams from the Flask server to render incoming print queues instantly.
   * **Localization Integration:** Pre-configured with internationalization (`intl`) pipelines that initialize Arabic ('ar') locale configurations instantly upon boot. This prevents formatting exceptions and interface crashes during runtime date parsing.

---

## 🏃‍♂️ 2. Step-by-Step Manual Execution Workflow

Currently, launching and coordinating the system requires manual process orchestration. The operator must open **three independent Windows PowerShell sessions** and execute the commands below in their absolute, non-negotiable sequence to prevent cross-component communication failures.

### 🗂️ Step 1: Initializing the Flask Backend Infrastructure
Open **PowerShell Window #1**, navigate to the server repository, activate the isolated environment, and spin up the Python backend server:

```powershell
# Navigate to the explicit local backend directory
cd C:\Users\Mounir\Desktop\printshop-local

# Activate the isolated Python virtual environment
.\venv\Scripts\Activate

# Execute the core server script to host the API services
python server.py
Expected Output: The terminal will display the active local hosting address (typically http://127.0.0.1:5000) along with active logging indicating that the database connections are listening and active.

🗂️ Step 2: Deploying the Administrative Operator Terminal (Windows Desktop)
Open PowerShell Window #2 and compile/execute the native Windows desktop platform target:

PowerShell
# Navigate to the shared frontend repository
cd C:\Users\Mounir\Desktop\laidani_print

# Launch the compiled desktop application on Windows
flutter run -d windows
Expected Output: The engine compiles the C++ desktop wrapper, initializes the Arabic calendar and structural date components via the intl package, and displays the secure worker login screen without interface freezing.

🗂️ Step 3: Launching the Customer Print Terminal (Android Emulator)
Open PowerShell Window #3 to boot the virtualization layer and push the mobile build target:

PowerShell
# Navigate to the shared frontend repository
cd C:\Users\Mounir\Desktop\laidani_print

# Launch the mobile application targeting the running Android emulator
flutter run -d emulator-5554
Expected Output: The Gradle engine builds the Android package, successfully bypasses the window_manager desktop channel bindings through system-level environment checks, passes the default Flutter splash logo screen, and opens the customer dashboard.

🛑 3. System Termination & Resource Cleanup Procedure
Failing to terminate the active system processes correctly results in dangling processes, port locking (Port 5000 already in use), and memory leakage across the host OS.

To perform a clean system shutdown manually:

Navigate to PowerShell Window #3 (Android) -> Press Ctrl + C -> Type Y and hit Enter.

Navigate to PowerShell Window #2 (Windows Desktop) -> Press Ctrl + C -> Type Y and hit Enter.

Navigate to PowerShell Window #1 (Flask Backend) -> Press Ctrl + C to stop the Python process and close the virtual environment socket.