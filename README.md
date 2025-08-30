<h1 align="center">🤖 Carrierwings – AI Mock Interview Application</h1>
<p align="center">
  <em>AI-powered platform to practice mock interviews, get instant feedback, and improve your skills</em>
</p>

<p align="center">
  <a href="https://carrierwings-p12.vercel.app/sign-in">
    <img src="https://img.shields.io/badge/🚀 Live%20Demo-00C853?style=for-the-badge&logo=vercel&logoColor=white" />
  </a>
</p>

---

## ✨ Overview
Carrierwings is an **AI-powered mock interview platform** built with **Next.js** that helps candidates prepare for real-world interviews.  
It generates **custom interview questions** based on the user’s **tech stack, position, and years of experience**, and provides **feedback & ratings** on recorded responses.

🔑 Key Highlights:
- 🎤 Voice-based interview simulation  
- 🤝 AI-generated questions using **Google Gemini AI**  
- 📝 Real-time **feedback & scoring system**  
- 🔒 Secure **Clerk authentication**  
- 📊 PostgreSQL database with **Neon + Drizzle ORM**  
- 🎨 Elegant UI with **Shadcn UI components**  

---

## 🚀 Features
- **AI-Powered Interviews** → Personalized Q&A powered by Gemini AI.  
- **Dynamic Question Sets** → Based on user’s profile (tech stack, role, experience).  
- **Voice Recording** → Capture answers using `react-webcam` & `react-record-hook`.  
- **Feedback System** → AI evaluates responses & provides detailed feedback + ratings.  
- **User Authentication** → Seamless signup/login with **Clerk**.  
- **Analytics Dashboard** → Track interview attempts and progress.  
- **Modern UI** → Built with **Shadcn UI** & TailwindCSS.  

---

## 🛠️ Tech Stack

**Frontend**  
<p>
  <img src="https://skillicons.dev/icons?i=nextjs,react,tailwind,javascript" />
</p>

**Backend & AI**  
<p>
  <img src="https://skillicons.dev/icons?i=nodejs,vercel" />
  <img src="https://img.shields.io/badge/Gemini%20AI-4285F4?style=for-the-badge&logo=google&logoColor=white" />
</p>

**Database & ORM**  
<p>
  <img src="https://skillicons.dev/icons?i=postgres" />
  <img src="https://img.shields.io/badge/Drizzle%20ORM-0A0A0A?style=for-the-badge&logo=drizzle&logoColor=white" />
  <img src="https://img.shields.io/badge/Neon%20DB-00E599?style=for-the-badge&logo=postgresql&logoColor=white" />
</p>

**Auth & Utilities**  
<p>
  <img src="https://img.shields.io/badge/Clerk-5A67D8?style=for-the-badge&logo=clerk&logoColor=white" />
  <img src="https://img.shields.io/badge/Webcam-FF6F00?style=for-the-badge&logo=video&logoColor=white" />
</p>

---



> (Add screenshots here, for example:)  
- 🔐 **Authentication Page**  
- 🎤 **Mock Interview Interface**  
- 📊 **Feedback & Ratings Dashboard**

---

## ⚡ Getting Started

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/your-username/carrierwings.git
cd carrierwings
npm install
# or
yarn install

NEXT_PUBLIC_CLERK_FRONTEND_API=your_clerk_key
CLERK_SECRET_KEY=your_clerk_secret
DATABASE_URL=your_neon_postgres_url
OPENAI_API_KEY=your_gemini_ai_key

npm run dev
Now visit: http://localhost:3000
📌 Roadmap
Export feedback report as PDF
Leaderboard & peer comparison
