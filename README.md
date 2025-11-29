
This is the frontend application for InstaHire — a platform where candidates can practice mock interviews, record audio responses, and receive AI-powered analysis.

---

## 🚀 Features
- Candidate onboarding UI
- Dashboard for assignments & interview invites
- Audio recording interface for mock interviews
- Question-by-question flow
- AI evaluation report display
- Recruiter UI for sending assignments (planned)
- Built with modern React architecture

---

## 🛠 Tech Stack
- React 18
- TypeScript
- Vite
- TailwindCSS
- Zustand (state management)
- React Query (API caching)
- Axios
- shadcn/ui (components)

---

## 📦 Project Setup

### 1. Clone the repository
```bash
git clone https://github.com/<your-username>/interviewai-frontend.git
cd interviewai-frontend
2. Install dependencies
bash
Copy code
npm install
3. Environment Configuration
Create a .env file with your environment-specific variables.

Example:

env
Copy code
VITE_API_BASE_URL=
⚠️ Do not commit real API URLs or sensitive values.

4. Run the Development Server
bash
Copy code
npm run dev
📁 Project Structure
css
Copy code
src/
  ├── components/
  ├── pages/
  ├── hooks/
  ├── store/
  ├── services/
  ├── utils/
  └── styles/
