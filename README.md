# fitTracker // Java 21 Web-Based Biometric Fitness Platform

fitTracker is a full-stack, web-based fitness and biometric telemetry tracking application built in **Java 21 LTS** with **Virtual Threads (Project Loom)** and a **zero-dependency embedded HTTP REST engine**. It serves a responsive mobile and desktop user interface featuring interactive 3D WebGL biometrics, a real-time cardiac ECG oscilloscope, and procedural Web Audio feedback.

---

## 📋 Requirements

Before setting up and running the application, ensure your environment meets the following prerequisites:

| Requirement | Supported Version / Specification | Notes |
|---|---|---|
| **Java Development Kit (JDK)** | **Java 21 LTS** (or higher) | Required to compile and run the backend (`java` and `javac`). Uses Java 21 Virtual Threads. |
| **Operating System** | macOS, Linux, or Windows (WSL / PowerShell) | Fully cross-platform POSIX and standard Java. |
| **Web Browser** | Google Chrome, Apple Safari, Mozilla Firefox, or Microsoft Edge | Modern browser with WebGL and Web Audio API enabled. |
| **Build Tools (Optional)** | Apache Maven 3.8+ | *Optional*: fitTracker has **zero external Maven dependencies** and compiles directly with JDK 21. A standard `pom.xml` is included for IDE integration. |

To verify your Java installation:
```bash
java -version
javac -version
```
> *Expected output: Java version `21` or higher.*

---

## 🏛️ Repository Structure

The repository is organized following clean separation of concerns between backend services, HTTP routing, data persistence, and web UI components:

```
fitTracker/
├── .gitignore                           # Git ignore rules for compiled classes, logs, and OS files
├── pom.xml                              # Standard Maven project descriptor (for IntelliJ / VS Code)
├── run.sh                               # One-click shell script to compile and launch the Java web server
├── build.sh                             # Build & automated test verification runner
├── README.md                            # Complete documentation, setup guide, and API specification
├── index.html                           # Single-page web application interface (chassis & full view)
├── styles.css                           # Luxury OLED dark glassmorphism styling
├── data/
│   └── fitness_store.json               # Atomic JSON persistence engine (persists across restarts)
├── js/                                  # Frontend client modules
│   ├── app.js                           # UI initialization and lifecycle orchestrator
│   ├── audio.js                         # Procedural Web Audio API sound synthesizer
│   ├── state.js                         # Reactive client state & async Java REST API synchronizer
│   ├── three-scenes.js                  # 3D WebGL models (Avatar, Orbit Rings, Heart, Fluid Cylinder)
│   └── ui.js                            # UI interactions, real-time ECG oscilloscope canvas, timers
└── src/                                 # Java 21 backend source code
    ├── main/java/com/fitness/
    │   ├── FitnessAppServer.java        # Main server entry point, Virtual Threads, routing & lifecycle
    │   ├── handler/
    │   │   ├── ApiHandler.java          # REST API endpoints dispatcher (/api/*), CORS, and JSON handling
    │   │   └── StaticFileHandler.java   # High-speed static web asset server with MIME type mapping
    │   ├── service/
    │   │   ├── BiometricsService.java   # Scientific formulas: BMI, Mifflin-St Jeor BMR, TDEE, Tanaka HR zones
    │   │   └── FitnessDataService.java  # Thread-safe state manager & atomic JSON disk persistence
    │   ├── model/
    │   │   ├── UserProfile.java         # Biometrics model (height, weight, age, activity level)
    │   │   ├── FitnessGoals.java        # Daily targets (steps, active calories, hydration, minutes)
    │   │   ├── WorkoutEntry.java        # Workout session model (exercise, muscle, sets, reps, load, calories)
    │   │   ├── WaterEntry.java          # Hydration intake log model
    │   │   └── DailyActivity.java       # Daily telemetry rollup model (steps, cardiac data, workouts)
    │   └── util/
    │       └── JsonUtil.java            # Zero-dependency, lightweight JSON parser and serializer
    └── test/java/com/fitness/
        └── FitnessAppTest.java          # Automated unit & integration test verification suite
```

---

## ⚙️ Project Setup

Follow these steps to set up the project on your local machine:

### 1. Clone or Navigate to the Workspace
```bash
cd /Users/mayank/Documents/fitTracker
```

### 2. Verify Execution Permissions
Ensure the helper scripts have execution permissions:
```bash
chmod +x run.sh build.sh
```

### 3. Build & Verify the Project
Compile the Java source files and execute the automated test suite to ensure system integrity:
```bash
./build.sh
```
You will see output confirming:
- Successful compilation of all Java classes into `bin/`
- Passing JSON serialization/deserialization tests
- Passing biometric computation verification (BMI, BMR, TDEE, HR zones)
- Passing persistence and thread-safe state operations

---

## 🚀 How to Run the Project

You can run the fitTracker platform using any of the following methods:

### Method 1: Using the Automated Launch Script (Recommended)
The launch script automatically checks your JDK, compiles any changed source files, and starts the server:
```bash
./run.sh
```
- By default, the application runs on **`http://localhost:8080`**.
- The script automatically attempts to launch your default web browser.
- Press `Ctrl + C` in your terminal to stop the server (a shutdown hook safely saves any pending data to disk).

To start on a custom port:
```bash
./run.sh --port=8082
```

---

### Method 2: Manual CLI Compilation and Execution
If you prefer running standard Java CLI commands directly:

```bash
# 1. Compile all Java source files into the bin directory
mkdir -p bin
javac -d bin $(find src/main/java -name "*.java")

# 2. Run the server
java -cp bin com.fitness.FitnessAppServer
```

To run on a specific port:
```bash
java -cp bin com.fitness.FitnessAppServer --port=9000
```

---

### Method 3: Using Apache Maven
If using Maven or importing into an IDE (IntelliJ IDEA, Eclipse, VS Code):

```bash
# Compile
mvn compile

# Execute
mvn exec:java -Dexec.mainClass="com.fitness.FitnessAppServer"
```

---

### Method 4: Accessing the Application in Your Browser
Once the server is running, open your web browser and navigate to:
```
http://localhost:8080
```
- **Desktop Mode**: Renders in an interactive smartphone chassis with a toggle button to expand to a full-window view.
- **Mobile Mode**: Automatically detects mobile viewports or Chrome DevTools device mode and expands edge-to-edge (`100dvh`).
- **Backend Status Indicator**: Check the top desktop bar or mobile status pills to confirm `"JAVA 21 ENGINE (ONLINE)"`.

---

## 🔌 REST API Specification

The embedded Java HTTP engine provides a full suite of RESTful endpoints under `/api/*`:

| HTTP Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/status` | System health, JVM version, Virtual Thread concurrency status, and uptime |
| `GET` | `/api/state` | Returns the complete current state (profile, goals, today's telemetry, history) |
| `POST` | `/api/sync` | Full bidirectional client-to-server state synchronization |
| `GET` / `POST` | `/api/profile` | Read or update biometric profile parameters (mass, height, age, activity level) |
| `GET` / `POST` | `/api/goals` | Read or update daily targets (step goal, caloric goal, water target) |
| `GET` | `/api/workouts` | Retrieve all workout sessions logged today |
| `POST` | `/api/workouts` | Log a new workout session with automatic calorie expenditure calculation |
| `DELETE` | `/api/workouts/{id}` | Delete a logged workout by ID |
| `GET` | `/api/exercises` | Retrieve the library of 18+ exercises categorized by target muscle group |
| `POST` | `/api/activity/steps` | Stream pedometer steps and recalculate distance & calories burned |
| `POST` | `/api/activity/heartrate`| Stream cardiac telemetry (BPM & training state) |
| `GET` / `POST` | `/api/water` | Retrieve hydration timeline or log water intake |
| `DELETE` | `/api/water/{id}` | Delete an individual hydration entry by ID |
| `POST` | `/api/weight` | Record a weigh-in and update historical weight trajectory |
| `POST` | `/api/biometrics/calculate` | On-demand computation of BMI, BMR, TDEE, Calorie targets, and Heart Rate Zones |
| `GET` | `/api/export` | Download complete telemetry and historical data as formatted JSON |
| `POST` | `/api/reset` | Re-calibrate application state back to factory defaults |

---

## 🔬 Biometric Science & Mathematical Models

All calculations in [`BiometricsService.java`](file:///Users/mayank/Documents/fitTracker/src/main/java/com/fitness/service/BiometricsService.java) implement peer-reviewed scientific methodologies:

1. **Body Mass Index (BMI)**:
   $$\text{BMI} = \frac{\text{weight (kg)}}{(\text{height (m)})^2}$$
   Classifications: *Underweight* ($<18.5$), *Normal / Optimal* ($18.5 - 24.9$), *Overweight* ($25.0 - 29.9$), and *High / Obese* ($\ge 30.0$).

2. **Basal Metabolic Rate (BMR) - Mifflin-St Jeor Formula**:
   - **Men**: $\text{BMR} = 10 \times \text{weight (kg)} + 6.25 \times \text{height (cm)} - 5 \times \text{age} + 5$
   - **Women**: $\text{BMR} = 10 \times \text{weight (kg)} + 6.25 \times \text{height (cm)} - 5 \times \text{age} - 161$

3. **Total Daily Energy Expenditure (TDEE)**:
   $$\text{TDEE} = \text{BMR} \times \text{Activity Multiplier}$$
   - *Sedentary*: $1.2$ | *Light Activity*: $1.375$ | *Moderate Activity*: $1.55$ | *Heavy Activity*: $1.725$ | *Athlete*: $1.9$

4. **Tanaka Maximum Heart Rate & Cardio Training Zones**:
   $$\text{Max HR} = 208 - (0.7 \times \text{age})$$
   - **Zone 1 (50-60%)**: Active Recovery & Warm-Up
   - **Zone 2 (60-70%)**: Aerobic & Fat Oxidation
   - **Zone 3 (70-80%)**: Cardiovascular Endurance
   - **Zone 4 (80-90%)**: Anaerobic Threshold
   - **Zone 5 (90-100%)**: Peak VO2 Max Sprint

---

## 🧪 Automated Testing & Verification

fitTracker includes a dedicated test suite in [`FitnessAppTest.java`](file:///Users/mayank/Documents/fitTracker/src/test/java/com/fitness/FitnessAppTest.java) that validates JSON parsing, biometric math accuracy, and state persistence with atomic disk writes.

To run the automated tests:
```bash
./build.sh
```
Or run directly via Java:
```bash
java -ea -cp bin com.fitness.FitnessAppTest
```
Expected output:
```text
Running fitTracker Java Test Suite...
  [✓] testJsonRoundtrip passed
  [✓] testBiometricsCalculations passed
  [✓] testStateOperationsAndPersistence passed

All 3 automated test suites passed successfully!
```

---

## ⌨️ Desktop Keyboard Shortcuts

When testing the web interface on desktop:

| Key | Tab / Action |
|---|---|
| `1` | Navigate to **Today / Home Feed** |
| `2` | Navigate to **3D Body & Workouts** |
| `3` | Navigate to **Vitals & ECG** |
| `4` | Navigate to **Hydration Matrix** |
| `5` | Navigate to **Profile & Biometrics** |
| `M` | Mute / Unmute Procedural Audio Synthesizer |
| `Space` | Start / Pause Rest Interval Timer |

## 👥 Team & Contributions

| Team Member | Role | Key Responsibilities |
| :--- | :--- | :--- |
| Abhay Chourasia | **Project Lead & Core Architecture** | Designed overall system architecture, user profile onboarding (`Create new user account`), state management, and module integration across all tracking tabs. |
| Mayank verma  | **UI/UX & Dashboard Frontend** | Built the responsive card-based dashboard (`Home`), navigation bar, custom visual badges, and interactive modal forms (`+ Log workout`, `+ Log meal`, `+ Log vitals`). |
| Paras  | **Health & Biometrics Module** | Implemented data models and calculations for `Body Metrics` (BMI, Body Fat %, Waist-to-Hip Ratio), `Vitals & Biometrics` (HR, BP, SpO2, Glucose), and `Sleep` efficiency scoring. |
| Arman  | **Activity, Nutrition & QA** | Developed the `Journal` workout logger, `Nutrition & Meals` macro tracker, `Cycle Tracking` phase predictor, input validation, and project documentation. |
