<h1 align="center">Hi, I'm Mahmoud EL-Sherif 👋</h1>

<p align="center">
  <b>Software Engineering Student · C++ · Backend</b>
</p>

<p align="center">
  <i>I started with a single C++ file that did everything.<br>
  Now I have a 36-class banking system, and I'm still refactoring it.</i>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=c%2B%2B&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/Visual%20Studio-5C2D91?style=flat-square&logo=visualstudio&logoColor=white" alt="Visual Studio">
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git">
  <img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub">
</p>

---

## 🚀 Featured Project: [Banking System](https://github.com/xrodex/Bank-Management-System-CPP)

A console-based banking application in C++ with **36 classes** across `Lib`, `Core`, `UI` and `Currency Exchange` modules, and one unified console design across every screen.

<p align="center">
  <a href="https://github.com/xrodex/Bank-Management-System-CPP">
    <img src="https://raw.githubusercontent.com/xrodex/Bank-Management-System-CPP/main/docs/project-infographic.png" alt="Banking System overview" width="520">
  </a>
</p>

### 📈 How it evolved

```
v1  Single procedural file
 ↓  split into functions
v2  Classes for Client / User
 ↓  separated logic from UI
v3  Layered architecture (Lib → Core → UI)
 ↓  added Currency Exchange + ATM modules
v4  Permissions, logs, PIN lock, daily limits
```

### ✨ What it does
### 🖥️ Real output

```text
+==============================================================+
|                        BANKING SYSTEM                        |
+--------------------------------------------------------------+
|                        MINI STATEMENT                        |
+--------------------------------------------------------------+
| User : admin                 Date : 6/12/2026                |
+==============================================================+

+------------+----------+----------+------------+--------------+
| Date       | Time     | Type     |     Amount |      Balance |
+------------+----------+----------+------------+--------------+
| 6/12/2026  | 18:24:33 | Withdraw |      40.00 |      5410.00 |
| 6/12/2026  | 18:24:33 | Deposit  |     250.00 |      5450.00 |
+------------+----------+----------+------------+--------------+

  Current Balance : $5410.00
```

| Area | Highlights |
|---|---|
| **Clients** | Add, list, update, delete, find |
| **Transactions** | Deposit, withdraw, transfers with a Transfer Log |
| **Users & access** | Bitmask permissions, Login Register, limited login attempts |
| **ATM** | Mini Statement, PIN lock after 3 attempts, daily withdrawal limit |
| **Currency Exchange** | Search by code/country, rate updates, calculator |

### 🧠 Design decisions

- **Why bitmask permissions?** One integer stores all of a user's access rights, and checking a permission is a single bitwise operation. It's compact, fast, and easy to extend.
- **Why layers?** Most screens call the Core classes and never touch files. The ATM screen still reads and writes its own files, and moving that into Core is on my roadmap before switching to SQLite.
- **Why template-based input validation?** One reusable validator for int, double and string instead of copy-pasted checks on every screen.

👉 [View the project](https://github.com/xrodex/Bank-Management-System-CPP)

---

## 🛠️ Technical Focus

| | |
|---|---|
| **Language** | C++ (OOP, templates, STL, file handling) |
| **Design** | Layered architecture, separation of responsibilities |
| **Learning** | Data Structures & Algorithms |
| **Tools** | Git, GitHub, Visual Studio |

---

## 🌱 Currently

- 🔧 Implementing **Linked List** and **Stack** from scratch in C++
- 🗄️ Next step for the Banking System: replace file storage with **SQLite**
- 🧪 Learning unit testing so I can test the Core layer properly

---

## 📫 Let's connect

I'm looking for **internship opportunities in C++ / Backend development**.
If you're hiring or want to talk code, I'd love to hear from you.

<p align="center">
  <a href="https://www.linkedin.com/in/mahmoudelsherif-dev/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">
  </a>
  &nbsp;
  <a href="https://github.com/xrodex">
    <img src="https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">
  </a>
</p>
