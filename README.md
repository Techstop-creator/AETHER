# 🌌 AETHER: Next-Gen Academic Management OS

AETHER is a premium, futuristic student operating system and academic management platform. Moving beyond traditional, boring portals, AETHER delivers a visually stunning dark-mode interface styled with cyberpunk glassmorphism, ambient lighting effects, and intuitive interactive tools to help students manage their educational journey.

---

## 🎨 Design System & Aesthetics
AETHER is styled using modern **Vanilla CSS** for maximum performance and layout fidelity, incorporating:
- **Glassmorphism**: Translucent panels with blur backdrops and subtle borders.
- **Ambient Glows**: Dynamically drifting glowing orbs that bring the UI to life.
- **Typography**: Sleek geometric font pairings (`Outfit` for branding, `Space Grotesk` for data/headers, `Inter` for content).
- **Responsive Layout**: Designed for seamless transitions from large desktop setups to mobile screens.

---

## 🛠 Core Modules

AETHER is divided into five specialized core modules:

1. **⬡ Nexus Map (`nexus.html`)**: An interactive prerequisite visualization topology showing students their past, current, and future courses as a node-link network.
2. **◈ Intelligence Hub (`analysis.html`)**: Advanced academic auditing that calculates GPA trends, credit status, overall academic health scores, and issues auto-generated probation warnings.
3. **◎ Chronicle Timeline (`chronicle.html`)**: A temporal layout visualizing the student's academic semesters and grades chronologically, forecasting graduation timelines.
4. **◉ Identity Profile (`profile.html`)**: A portal for secure user updates, custom avatar uploads, password changes, and credential mapping.
5. **⊞ Config Editor**: Tools to adjust semester targets, academic loads, and timeline constraints.

---

## 💻 Tech Stack & Architecture

- **Backend**: Python 3.x with **Flask** (`app.py`) & **Flask-CORS** for secure local development.
- **Frontend**: HTML5, Vanilla JavaScript, and advanced Vanilla CSS custom variables.
- **Database**: **MongoDB** (native or Atlas cloud cluster) for storing persistent user accounts, master course directories, and student progress indices.
- **Security**: Local session isolation linked to unique user IDs and roll numbers.

---

## 🚀 Quick Start & Installation

### Prerequisites
Make sure you have Python 3.8+ installed on your system.

### 1. Configure the Database
In [app.py](file:///c:/Users/DELL/OneDrive/Desktop/Iteration3_final/Iteration3_final/Iteration3_final/Iteration3_final/app.py), update the MongoDB connection string if you wish to use your own cloud Atlas database:
```python
MONGO_URI = "your_mongodb_connection_string"
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the Development Server
```bash
python app.py
```

### 4. Access AETHER
Navigate to **`http://localhost:3000`** in your browser.

---

*Note: Ensure the backend [app.py](file:///c:/Users/DELL/OneDrive/Desktop/Iteration3_final/Iteration3_final/Iteration3_final/Iteration3_final/app.py) is running to allow proper MongoDB user session queries and registration.*
