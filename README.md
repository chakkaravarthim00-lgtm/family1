# KinControl AI - AI-Powered Family Assistant Platform

**KinControl AI** is a full-stack, real-time family assistant application designed to manage household communication, budgeting, physical safety, decision-making, food nutrition, and family milestone memories. It features a multi-agent Gemini AI architecture with low-latency voice synthesis and recognition.

---

## 🌟 Tech Stack & System Architecture

- **Frontend**: React 18, Vite, Tailwind CSS (Mission Control Dark Theme `#060a12`, `#0b1120`), Lucide Icons, Recharts for visual data dashboards.
- **Backend**: FastAPI (Python), SQLAlchemy Async ORM, Pydantic V2, WebSockets.
- **AI Engine**: Google Gemini API (`google-genai` SDK) powering 8 specialized AI agents with fallback offline intelligence.
- **Voice System**: Web Speech API (`webkitSpeechRecognition` STT + `speechSynthesis` TTS) with Natural Human vs. Robotic AI mode toggle.
- **Auth & Security**: JWT Tokens with Role-Based Access Control (`PARENT` vs `CHILD`).
- **Safety Consent UX**: Explicit, transparent location notice indicator for minor safety tracking with full child control.

---

## 🚀 Step-by-Step Setup & Run Instructions

### 1. Prerequisites
- **Python 3.9+**
- **Node.js 18+** & `npm`

---

### 2. Backend Setup (FastAPI)

1. Open a terminal in the `backend` directory:
   ```bash
   cd backend
   ```

2. Create and activate a Python virtual environment:
   ```bash
   # Windows
   python -m venv venv
   .\venv\Scripts\activate

   # Linux / macOS
   python3 -m venv venv
   source venv/bin/activate
   ```

3. Install required Python packages:
   ```bash
   pip install -r requirements.txt
   ```

4. *(Optional)* Configure your Gemini API Key:
   - Set environment variable:
     ```bash
     # Windows PowerShell
     $env:GEMINI_API_KEY="your_gemini_api_key_here"

     # Linux / macOS
     export GEMINI_API_KEY="your_gemini_api_key_here"
     ```
   *(Note: If no API key is provided, the platform automatically activates smart fallback agent responses so all features work seamlessly).*

5. Start the FastAPI backend server:
   ```bash
   python main.py
   ```
   The backend API will run at `http://localhost:8000`. API documentation is available at `http://localhost:8000/docs`.

---

### 3. Frontend Setup (React + Vite)

1. Open a new terminal in the `frontend` directory:
   ```bash
   cd frontend
   ```

2. Install npm dependencies:
   ```bash
   npm install
   ```

3. Launch the Vite dev server:
   ```bash
   npm run dev
   ```
   Open `http://localhost:3000` in your browser to access the KinControl AI Mission Control Dashboard!

---

## 🤖 Multi-Agent System Breakdown

| Agent Name | Functionality & Scope |
| :--- | :--- |
| **Chat Agent** | Handles open-ended family Q&A, context memory, and private AI chat space |
| **Budget Agent** | Categorizes spending, provides savings tips, and calculates natural language price queries |
| **Money Agent** | Manages parent-to-child allowances, follows up on spending, and fosters youth financial literacy |
| **Safety Agent** | Geofence arrival/departure alerts (College → Home), battery alerts, and transparent consent UX |
| **Decision Agent** | Synthesizes voting consensus for family polls and provides non-authoritative dispute mediation |
| **Nutrition Agent** | Estimates meal protein/vitamins, computes wellness scores, and suggests healthier food swaps |
| **Memory Agent** | Tracks wedding/function gift registry (money/gold) with YoY reciprocity reminders and achievement cheers |
| **Voice Agent** | Formats text for low-latency Web Speech TTS audio synthesis |

---

## 🎨 UI Aesthetics & Mission Control Guidelines
- **Dark Mission Control Palette**: Deep space navy `#060a12` and slate dark `#0b1120`.
- **Neon Glow Accents**: Cyan `#38bdf8` and Emerald `#34d399` highlight badges and glowing panels.
- **Glassmorphism**: Backdrop blur with subtle translucent borders.
