# Mentor-Link
Mentor-Link is a web-based mentorship platform designed for NGOs to connect students (mentees) with mentors, facilitators, and alumni. The platform provides structured mentorship aimed at enhancing personal growth, academic readiness, technical skills, communication, and career awareness.
---
## 🚀 Features
* **Role-based Access**: Separate dashboards for mentees, mentors, facilitators, and alumni.
* **Mentorship Matching**: Smart pairing of students with suitable mentors.
* **Session Management**: Schedule, track, and review mentorship sessions.
* **Progress Tracking**: Monitor student growth in academics, technical skills, and communication.
* **Alumni Connect**: Bridge students with alumni for career guidance.
* **NGO-Focused**: Designed with NGOs in mind for scalable mentorship programs.
---
## 🛠️ Tech Stack
* **Frontend**: React.js, Tailwind CSS / Bootstrap
* **Backend**: Node.js, Express.js
* **Database**: MongoDB (Mongoose ODM)
* **Authentication**: JWT-based secure authentication
* **Deployment**: (Planned: Vercel/Netlify for frontend, Render/Heroku for backend, MongoDB Atlas)
---
## 📂 Project Structure
```
mentor-link/
│── client/           # React frontend
│── server/           # Node.js + Express backend
│── models/           # Mongoose models
│── routes/           # API routes
│── controllers/      # Business logic
│── config/           # Database & environment setup
│── package.json
│── README.md
```
---
## ⚙️ Installation & Setup
### Prerequisites
* Node.js (>=16)
* MongoDB (local or Atlas)
* npm or yarn
### Clone Repository
```bash
git clone https://github.com/your-username/mentor-link.git
cd mentor-link
```
### Install Dependencies
#### Backen
```bash
cd server
npm install
```
#### Frontend
```bash
cd client
npm install
```
### Setup Environment Variables
Create a `.env` file in the `server/` directory:
```
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```
### Run the Application
#### Backend
```bash
cd server
npm run dev
```
#### Frontend
```bash
cd client
npm start
```
Application runs on:
* Frontend: `http://localhost:3000`
* Backend: `http://localhost:5000`
---
## 🤝 Contribution
Contributions are welcome! Please fork the repo, create a branch, and submit a PR.
1. Fork the project
2. Create your feature branch (`git checkout -b feature/newFeature`)
3. Commit your changes (`git commit -m 'Add some feature'`)
4. Push to the branch (`git push origin feature/newFeature`)
5. Open a Pull Request
---
## 📌 Future Enhancements
* AI-driven mentor-mentee matching
* Video conferencing integration
* Analytics dashboard for NGOs
* Gamification for student engagement
---
## 📜 License
This project is licensed under the MIT License.
---

## 👨‍💻 Author

**Jaykumar (JK)**
**Pranisha**

Passionate about building impactful web applications using MERN stack.
