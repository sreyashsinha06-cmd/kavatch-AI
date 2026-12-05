# KavachLive: The Digital Arrest Panic-Breaker

**Built for the "Fraud Shield: Fighting AI-Powered Scams" Challenge**

KavachLive is a high-contrast, ultra-simple, zero-clutter emergency web application designed to break the psychological panic of **"Digital Arrest" scams** in real time.

---

## 1. The Problem Solved (Stage 02: The Hook — Digital Arrest Scams)

In India, scammers impersonating **CBI, TRAI, Narcotics Control Bureau (NCB), Customs, or Cyber Crime Police** on voice and video calls (WhatsApp/Skype) trap victims in a state of acute fear. They claim the victim's Aadhaar or bank account is linked to illegal parcels or money laundering, place them under fake **"Digital Arrest"**, and use **psychological hooks**:

- **Fake Authority:** Uniformed actors, fake court/CBI logos, and official-sounding jargon.
- **Isolation Tactics:** *"Lock your room door and do not tell your family or anyone."*
- **Artificial Urgency:** *"Pay within 10 minutes or local police will raid your house."*
- **Financial Coercion:** *"Transfer funds to an RBI verification/escrow account; it is 100% refundable."*

When victims are panicked and isolated, they cannot think critically. **KavachLive** acts as an immediate **Panic-Breaker**—a calm, unmistakable life-saver button that exposes the scammer's tactics in real time and reconnects the victim with their family.

---

## 2. Target Users

- **Elderly parents** who may not recognize fake Skype/WhatsApp video warrants.
- **Students & young professionals** intimidated by fake legal/customs threats.
- **Non-tech-savvy users** who need large fonts, clear buttons, plain English, and zero developer jargon.

---

## 3. Key Features

1. **"I'M ON A SCAM CALL" Emergency Co-Pilot (Live Interactive Mode)**
   - Giant pulsing SOS button on the home screen.
   - **Giant Red Action Banner:** *"STOP. Indian Police & CBI NEVER conduct 'Digital Arrests' on WhatsApp or Skype. Hang up immediately."*
   - **1-Click Realistic Demo Scenarios** (*Fake CBI Customs Parcel Threat*, *Fake TRAI SIM Block Threat*, *Fake Narcotics / Money Laundering Threat*) with optional Web Speech voice read-aloud, plus live microphone speech recognition and manual text input.
   - **Real-Time Psychological Hook Detector:** Automatically highlights *Isolation Tactic*, *Fake Authority*, *Artificial Urgency*, and *Financial Coercion* as lines appear.

2. **Instant "Reality Check" Verification Tool**
   - Paste any suspicious WhatsApp/SMS message or call description to get a clear **Risk Meter** (`Likely Safe`, `Suspicious`, `Confirmed Scam Pattern`) with plain-English reasons.
   - **3 Official Law Enforcement Myth-Buster Cards** explaining what real police, CBI, and banks NEVER do.
   - Works 100% offline with built-in heuristics, plus an **optional Gemini API key** modal for judges who want to test live LLM analysis.

3. **One-Tap "Family Shield" Alert Simulator**
   - Generates an instant emergency alert (*"URGENT: I am on a suspicious call claiming to be Police/CBI. Please call me right now to help verify."*) ready to send via **WhatsApp**, **SMS**, or **Copy to Clipboard**, breaking the scammer's isolation trap in seconds.

4. **Interactive "2-Minute Scam Drill" (Prevention Mode)**
   - A gamified 30-second-per-round call simulator where users spot red flags under a countdown timer to build calm muscle memory.

---

## 4. Tech Stack & Zero-Backend Architecture

- **Frontend:** React 18, Vite, Tailwind CSS, Lucide Icons
- **100% Self-Contained:** Runs completely in the browser with no private backend, no `localhost` URLs, and no required environment variables.
- **Static Deployment Ready:** Configured with `base: './'` in `vite.config.js` for seamless deployment on **GitHub Pages** and **Vercel**.

---

## 5. Local Development & Live Demo Instructions

### Run Locally
```bash
npm install
npm run dev
```

### Build for Production (GitHub Pages / Vercel)
```bash
npm run build
```
The production static bundle is generated in `dist/`.

### Quick Judge Walkthrough (No Setup Needed)
1. Click the giant red **"I'M ON A SCAM CALL"** button on the home screen.
2. Click **"1-Click Demo: Fake CBI Customs Parcel Threat"** to watch the live transcript, optional voice audio, and real-time **Psychological Hook Detector** light up.
3. Visit **Reality Check** to test the Risk Meter with 1-click preset messages and view the 3 Myth-Buster cards.
4. Visit **Family Shield** to trigger the 1-tap WhatsApp/SMS isolation-breaker alert.
5. Visit **2-Min Drill** to play the 30-second Red Flag spotting game.
