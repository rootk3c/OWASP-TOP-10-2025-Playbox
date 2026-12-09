# 🛡️ OWASP TOP 10 2025 PLAYBOX

> 🚀 A Docker-based vulnerable web application lab for learning and practicing the **OWASP Top 10 (2025)** in a safe local environment.

---

> [!IMPORTANT]
> ## 🔍 White-Box Challenges — Read This First!
> **Challenge A03** and **Challenge A07** are **white-box challenges**.
>
> 📜 They require **source code review** to solve. Black-box testing alone won't be enough — dig into the code inside `challenges/` to find the vulnerability.
>
> 🚫 **DON'T CHEAT.** Looking for the flags directly only robs you of the learning — a flag you didn't earn is worth nothing. 🏴

---

# 📖 Overview

OWASP TOP 10 2025 PLAYBOX is a hands-on playground containing intentionally vulnerable applications and scenarios designed for:

- 🎓 Cybersecurity students
- 🐞 Bug bounty beginners
- 🏴 CTF players
- 🔬 Security researchers
- 💻 Developers learning secure coding

All labs run locally using Docker containers.

---

# ✨ Features

- 🧩 Multiple vulnerable challenges
- 🏠 Localhost-only deployment
- 🐳 Docker isolated environments
- ⚡ Easy start/stop scripts
- 🌍 Cross-platform support
- 🧑‍💻 Beginner-friendly setup

---

# 📋 Prerequisites

Before running the project, ensure you have:

## ✅ Required

- 🐳 Docker Desktop installed and running
- 🌐 Internet connection during the first launch

### 🛠️ Docker Installation

#### 🪟 Windows / 🍎 macOS
Install Docker Desktop.

#### 🐧 Linux
Install Docker Engine + Docker Compose.

---

# 📂 Project Structure

```bash
PLAYBOX/
│
├── challenges/
├── dashboard/
│
├── start_lab.bat
├── stop_lab.bat
│
├── start_lab.sh
├── stop_lab.sh
│
└── README.md
```

---

# 🚀 Getting Started

## 🪟 Windows

1. Start Docker Desktop
2. Wait until Docker is fully initialized
3. Run:

```bash
start_lab.bat
```

This will start all challenge containers locally.

### 🛑 Stop the lab

```bash
stop_lab.bat
```

---

## 🐧 Linux / 🍎 macOS

Open terminal inside the project directory.

### 🔐 Make scripts executable

```bash
chmod +x start_lab.sh
chmod +x stop_lab.sh
```

### ▶️ Start the lab

```bash
./start_lab.sh
```

### ⏹️ Stop the lab

```bash
./stop_lab.sh
```

---

# 🌐 Accessing the Challenges

After startup, access the labs through:

```bash
http://localhost:[given_port]
```

Some challenges may expose additional ports depending on the scenario.

---

# 🎯 OWASP Topics Covered

This project includes challenges related to:

- 🔓 Broken Access Control
- 🔐 Cryptographic Failures
- 💉 Injection
- 🧠 Insecure Design
- ⚙️ Security Misconfiguration
- 📦 Vulnerable and Outdated Components
- 👤 Identification and Authentication Failures
- 📂 Software and Data Integrity Failures
- 📜 Security Logging and Monitoring Failures
- 🌍 Server-Side Request Forgery (SSRF)

---

# 📝 Notes

- ⚠️ This environment is intentionally vulnerable.
- 📚 Use only for educational and authorized testing purposes.
- 🚫 Do not expose containers to the public internet.

---

# 🛠️ Troubleshooting

## ❌ Docker not detected

Ensure Docker Desktop or Docker service is running before starting the lab.

---

## ⚠️ Port conflicts

If a container fails to start:

- Stop other services using the same port
- Remove old containers if necessary

---

## 🐢 Slow first startup

The first launch may take time because Docker images and dependencies are downloaded.

---

# ⚖️ Disclaimer

This project is created strictly for:

- 🎓 Cybersecurity education
- 🧪 Ethical hacking practice
- 🛡️ Security awareness training

The author is not responsible for misuse of this project.

---

# 👨‍💻 Author

**rootk3c**
