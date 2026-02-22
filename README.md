# SkillSync - AI-Powered Resume Shortlister 🚀

**SkillSync** is a high-performance, AI-driven recruitment tool designed to automate the initial screening process. It uses Google's Gemini AI to intelligently analyze, score, and rank resumes against specific job descriptions in seconds.

![SkillSync Banner](public/images/main.png)

## ✨ Features

- ⚡ **Instant Rankings**: Automatically score and rank candidates based on compatibility.
- 📦 **Batch Analysis**: Upload multiple resumes (PDF) and process them all at once.
- 🧠 **AI-Powered Insights**: Deep semantic analysis of skills, experience, and education using Gemini AI.
- 📧 **Automated Communication**: Generate personalized shortlist emails and send them via Brevo integration.
- 🔍 **Detail-Oriented**: View found/missing keywords, soft skills, and detailed experience breakdowns for every candidate.
- 🎨 **Modern UI**: Clean, responsive dashboard built with a professional recruiter experience in mind.

## 🛠️ Tech Stack

- **Backend**: Node.js, Express.js
- **AI Engine**: Google Gemini AI (@google/generative-ai)
- **Email Service**: Brevo (sib-api-v3-sdk)
- **File Handling**: Multer, pdf-parse
- **Frontend**: Vanilla HTML/JS, CSS, Feather Icons

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v16 or higher)
- [Gemini API Key](https://aistudio.google.com/app/apikey)
- [Brevo API Key](https://www.brevo.com/) (for email notifications)

### Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/your-username/SkillSync.git
   cd SkillSync
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Configure Environment Variables**:
   Create a `.env` file in the root directory and add the following:
   ```env
   PORT=3000
   GEMINI_API_KEY=your_gemini_api_key_here
   GEMINI_MODEL=models/gemini-1.5-flash
   BREVO_API_KEY=your_brevo_api_key_here
   SENDER_EMAIL=your-email@example.com
   SENDER_NAME="SkillSync Recruitment"
   ```

4. **Run the application**:
   ```bash
   npm start
   ```
   The app will automatically open at `http://localhost:3000`.

## 📁 Project Structure

```text
SkillSync/
├── lib/             # Core logic (eligibility, mailer)
├── public/          # Frontend assets (HTML, CSS, JS)
├── uploads/         # Temporary storage for resume uploads
├── .env             # Environment configuration
├── server.js        # Main Express server & API endpoints
└── package.json     # Project dependencies
```

## 🌐 Deployment

### 1. Render (Recommended)
1. Create a new **Web Service** on Render.
2. Connect your GitHub repository.
3. Use the following settings:
   - **Environment**: `Node`
   - **Build Command**: `npm install`
   - **Start Command**: `node server.js`
4. Add all environment variables from your `.env` file in the **Environment** tab.

### 2. Vercel
1. Import your project into Vercel.
2. Vercel will automatically detect the Node.js project.
3. Configure **Environment Variables** in the project settings.
4. Deploy!

### 3. Railway
1. Connect your repo to Railway.
2. Railway will detect the `package.json` and deploy automatically.
3. Add your `.env` variables in the **Variables** tab.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 👤 Author

**Sudhanshu Singh**
- Email: [sudhanshu6073@gmail.com](mailto:sudhanshu6073@gmail.com)

---
*Made with ❤️ by SkillSync Team*
