# Kinespira

# 🫁 Kinespira — Respiratory Kinesiology App

> **Guided breathing for mental wellness.**
> A mobile-first health app that translates clinical respiratory kinesiology protocols into daily digital routines — helping users reduce stress, improve sleep, and build emotional resilience.

🌐 **Live Demo:** [kinespira.com](https://kinespira.com) *(coming soon)*
📱 **Built with:** React Native · Supabase · Python

---

## 📸 Screenshots

<div align="center">
  <img src="./assets/screenshot-breathing.png" alt="Guided breathing circle" width="300"/>
  <br/>
  <em>Core feature: animated breathing circle (box breathing 4-4-4-4)</em>
</div>

<div align="center" style="display: flex; gap: 20px; margin-top: 20px;">
  <img src="./assets/screenshot-dashboard.png" alt="Progress dashboard" width="300"/>
  <img src="./assets/screenshot-routines.png" alt="Breathing routines" width="300"/>
</div>

---

## 🚀 About the Project

**Kinespira** is a mobile health app built by a licensed kinesiologist specializing in mental health. It brings evidence-based breathing techniques (box breathing, diaphragmatic breathing, 4-7-8) into a simple, daily digital experience.

### 🎯 The Problem
Stress, anxiety, and poor sleep are rising globally. Clinical breathing interventions work — but patients rarely practice them consistently outside therapy sessions.

### 💡 The Solution
Kinespira turns clinical respiratory kinesiology into **short, guided daily routines** with:
- Animated breathing circles (visual + haptic guidance)
- Progress tracking and streaks
- Personalized routine suggestions based on stress/sleep data
- Multi-language support (Spanish / English)

### 🔬 Clinical Foundation
Built by **Cecilia Gatica**, licensed kinesiologist with a Master's in Health Law and CS50 AI (Harvard). Protocols are based on peer-reviewed respiratory kinesiology research, adapted for self-guided use.

---

## 🛠️ Tech Stack

### Mobile
- **React Native (Expo)** — Cross-platform iOS & Android
- **TypeScript** — Type-safe codebase
- **Reanimated** — Smooth breathing animations

### Backend
- **Supabase** — PostgreSQL, Auth, Realtime, Storage
- **Python (FastAPI)** — Routine recommendation engine (ML model from Kaggle)

### Data & AI
- **Kaggle Notebook**: [Sleep & Mental Health Analysis](https://www.kaggle.com/ceciliagatica) — informs the routine suggestion logic
- **Scikit-learn** — Random Forest model predicting sleep quality from lifestyle data

### Design
- **Palette**: Terracotta `#C65D3C`, white, dark gray `#2D2D2D`, soft gray `#F5F5F5`
- **Typography**: Poppins (SemiBold headings, Regular body)
- **Accessibility**: WCAG 2.1 AA compliant

### Deployment
- **Vercel** — Landing page & docs
- **EAS Build (Expo)** — Mobile app distribution

---

## 🏗️ Project Structure
kinespira/
├── app/
│   ├── (tabs)/
│   │   ├── breathing.tsx        # Guided breathing session
│   │   ├── routines.tsx         # Routine library
│   │   ├── dashboard.tsx        # Progress & stats
│   │   └── profile.tsx          # User settings
│   ├── _layout.tsx
│   └── index.tsx
├── components/
│   ├── BreathingCircle.tsx      # Animated breathing guide
│   ├── RoutineCard.tsx
│   └── ProgressChart.tsx
├── lib/
│   ├── supabase.ts              # Supabase client
│   └── ml-model.ts              # Routine recommendation
├── assets/
│   └── images/
├── app.json
└── package.json##


---

## ⚙️ Getting Started

### Prerequisites
- Node.js 18+
- npm or yarn
- Expo CLI (`npm install -g expo-cli`)
- Supabase account (free tier)

### Installation

1. **Clone the repository**
git clone https://github.com/CeciG10/Kinespira.git
cd Kinespira

2. Install dependencies
npm install

3. Set up environment variables
Create a .env file:

4. Run the app
npx expo start

🧪 Key Features

    ✅ Guided breathing sessions — Box breathing, 4-7-8, diaphragmatic
    ✅ Animated breathing circle — Visual + haptic feedback
    ✅ Daily streaks & progress tracking — Supabase-powered
    ✅ Personalized routine suggestions — ML model based on stress/sleep data
    ✅ Multi-language — Spanish & English (i18n)
    ✅ Offline mode — Sessions work without internet
    ✅ GDPR-compliant — Data privacy by design (Master's in Health Law)

🗄️ Database Schema (Supabase)

-- Users table (extends Supabase Auth)
CREATE TABLE profiles (
  id UUID REFERENCES auth.users PRIMARY KEY,
  preferred_language TEXT DEFAULT 'es',
  created_at TIMESTAMP DEFAULT NOW()
);

-- Breathing sessions
CREATE TABLE sessions (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES profiles(id),
  routine_type TEXT NOT NULL,
  duration_seconds INT NOT NULL,
  completed_at TIMESTAMP DEFAULT NOW()
);

-- Daily mood & stress logs
CREATE TABLE mood_logs (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES profiles(id),
  stress_level INT CHECK (stress_level BETWEEN 1 AND 10),
  sleep_hours DECIMAL(3,1),
  logged_at TIMESTAMP DEFAULT NOW()
);


🧠 AI Integration
The routine recommendation engine uses a Random Forest model trained on sleep & lifestyle data (see Kaggle notebook
). It suggests breathing routines based on:

    Recent stress levels
    Sleep quality trends
    Practice consistency
__________________________________________________________________________________________________________________________

🚧 Roadmap

    Apple Health & Google Fit integration
    Wearable support (Apple Watch, Wear OS)
    Guided audio sessions (voice + ambient sounds)
    Community features (anonymous progress sharing)
    Clinical dashboard for kinesiologists
_____________________________________________________________________________________________________________________________

🤝 Contributing
This is a personal health tech project. Feedback, bug reports, and feature suggestions are welcome! Open an issue or reach out directly.
📬 Contact & Portfolio
Cecilia Gatica
Fullstack Developer · Health Tech Founder · Licensed Kinesiologist

    📧 gaticakinesiologia@gmail.com
    💼 LinkedIn
    🐙 GitHub
    🌐 kinesaludmental.com
    📊 Kaggle

🇨🇱 Based in Viña del Mar, Chile — Open to relocation to Norway/Europe 🇳🇴
___________________________________________________________________________________________________________________________________

📄 License
Proprietary. © 2026 Cecilia Gatica. All rights reserved.












