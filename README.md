# ⚡ Realtime Collaboration Tracker

A team-isolated, real-time collaboration platform for hackathons and short-term projects.

---

## 🚀 Quick Start (VS Code)

### Prerequisites
- Node.js v16 or higher → https://nodejs.org
- npm (comes with Node.js)

### Steps

```bash
# 1. Open the project folder in VS Code

# 2. Open the integrated terminal (Ctrl + ` or View → Terminal)

# 3. Install dependencies
npm install

# 4. Start the development server
npm start
```

The app will open automatically at **http://localhost:3000**

---

## 📁 Project Structure

```
realtime-collab-tracker/
├── public/
│   └── index.html              # HTML entry point
├── src/
│   ├── App.jsx                 # Root component (auth routing)
│   ├── index.js                # React DOM entry point
│   ├── store/
│   │   └── store.js            # In-memory data store (simulates backend)
│   ├── utils/
│   │   └── helpers.js          # Utility functions & constants
│   └── components/
│       ├── Input.jsx           # Reusable input field
│       ├── AuthScreen.jsx      # Login / Register screen
│       ├── TeamSetupScreen.jsx # Create team / Join via invite
│       ├── Dashboard.jsx       # Main dashboard with sidebar
│       └── tabs/
│           ├── OverviewTab.jsx # Stats, live feed, top contributors
│           ├── TasksTab.jsx    # Kanban task board
│           ├── CommitsTab.jsx  # Commit tracker
│           ├── NotesTab.jsx    # Shared team notes
│           └── TeamTab.jsx     # Team members & invitations
├── package.json
└── README.md
```

---

## ✨ Features

| Feature | Description |
|---|---|
| 🔐 Auth | Register & login with session management |
| 🏗️ Create Team | Become admin, invite members via email |
| 📨 Join Team | Accept email invitations only |
| ✅ Task Board | Kanban-style board (To Do → In Progress → Completed) |
| ⚡ Commits | Log commits with message + branch |
| 📝 Notes | Share notes with your team |
| 🏆 Top Contributors | Team-scoped leaderboard |
| 🔴 Live Feed | Simulated real-time activity every 7–12 seconds |
| 🔒 Data Isolation | All data scoped to team_id |

---

## 🧪 How to Test

1. **Register** a new account
2. Click **"Create a Team"** and give it a name
3. You'll land on the dashboard with seeded demo members & data
4. Explore tabs: Tasks, Commits, Notes, Team
5. Use **"Invite Member"** in the sidebar (admin only)
6. Register a second account → **"Join via Invite"** → accept the invitation

---

## 🛠️ Tech Stack

- **Frontend**: React 18, plain CSS-in-JS
- **State/Store**: In-memory JavaScript store (no backend required)
- **Realtime**: Simulated via `setInterval` (drop-in replaceable with Socket.IO)
- **Fonts**: DM Sans + Space Grotesk (Google Fonts)

---

## 🔄 Upgrading to Real Backend

The `src/store/store.js` file is the only layer to replace when connecting a real backend:
- Replace `store.register/login` → POST `/api/auth`
- Replace `store.createTeam` → POST `/api/teams`
- Replace `store.getTeamTasks` → GET `/api/teams/:id/tasks`
- Replace `setInterval` simulation → Socket.IO `socket.on('activity', ...)`

---

## 📞 Support

Built for hackathons. Feel free to extend, fork, or modify freely.
