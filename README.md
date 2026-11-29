# VOXORA 2.0 — National Civic Voice DPI

Voice-first multilingual public grievance redressal and anti-corruption platform built for Bharat.

VOXORA empowers elderly citizens, daily-wage workers, homemakers, and regional-language speakers across India to report civic and life-safety issues simply by speaking in their mother tongue—with zero typing, zero English barriers, and built-in citizen verification to prevent "fake closures."

---

# Key Features
- 7 Indian Languages (Speech + UI + Audio Read-Back):** Supports English, हिन्दी (Hindi), ಕನ್ನಡ (Kannada), தமிழ் (Tamil), తెలుగు (Telugu), मराठी (Marathi), and বাংলা (Bengali).
- Cross-Language Governance Bridge: Preserves the citizen's original vernacular transcript while generating a normalized **Official Administrative English Summary** for municipal engineers.
- **15-Minute Ward Life-Safety SOS Triage:** Automatically detects urgent hazards (fallen live wires, open manholes, flash flooding, gas leaks) and triggers a high-priority SOS countdown.
- Community Voice Clustering: Groups duplicate nearby reports at the same landmark into a **Verified Community Cluster** (e.g., *"14 Citizens Affected"*) to escalate ward priority.
- Offline Dead-Zone Vault: Saves voice complaints locally during rural or monsoon network blackouts and auto-syncs when connectivity returns.
- Tamper-Proof QR Receipt & Anti-Corruption Audit: Issues a `VOX-2026-XXXXXX` QR receipt with spoken confirmation and lets citizens verify or dispute resolved work (`Verify Fixed` vs. `Dispute: Fake Closure`), updating a live **Public Ward Transparency Scoreboard**.

---

 How to Run (Zero Secret Keys Required)
This prototype runs 100% client-side using standard browser APIs (Web Speech API, SpeechSynthesis, HTML5 Canvas, and `localStorage`)—**no `.env` file, API keys, or backend server installation required.**

Option 1: Open Directly
1. Clone or download this repository.
2. Open `index.html` in **Google Chrome** or **Microsoft Edge**.
3. Allow microphone access when prompted (or use the built-in **"Simulate Field Voice"** and **"Trigger 15-Min SOS"** buttons for instant testing).

 Option 2: Run via Local Server (Recommended for Persistent Mic Permissions)
```bash
python -m http.server 8000

Then open `http://localhost:8000` in Chrome or Edge.



 #Tech Stack
- Frontend: Vanilla HTML5, CSS3 (Responsive Bento & Luminous Voice Orb UI), JavaScript (ES6+)
- Voice & Audio: Web Speech API (`SpeechRecognition`), Web Speech Synthesis (`TTS`), Web Audio API, HTML5 Canvas Waveform Visualizer
- Persistence: Client-side `localStorage` Offline Queue & Audit Ledger

