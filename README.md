 <div align="center">

# 👤 Personal Profile App

**A simple personal profile application built with Node.js and Express.js, featuring multiple routes and a JSON API.**

<br/>

![Node.js](https://img.shields.io/badge/Node.js-JavaScript_Runtime-339933?style=for-the-badge&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-Web_Framework-000000?style=for-the-badge&logo=express&logoColor=white)
![API](https://img.shields.io/badge/REST-JSON_API-blue?style=for-the-badge)

</div>

---

## 📌 About The Project

The **Personal Profile App** is a simple web application that uses Express.js to create an HTTP server and provide personal profile information through different GET routes.

It includes routes for a homepage, hobbies, skills, and a JSON API endpoint that returns profile details.

This project was built as part of the **freeCodeCamp Back End Development and APIs Certification**.

## ✨ Features

- Express.js HTTP server running on port `3000`.
- Homepage route with a welcome message.
- Dedicated routes for hobbies and skills.
- JSON API endpoint for profile information.
- Organized routing using Express.js.

## 🛠️ Technologies Used

<div align="center">

| Technology | Purpose |
|:---:|:---:|
| Node.js | JavaScript runtime |
| Express.js | HTTP server and routing |
| JavaScript | Application logic |
| npm | Package management |
| JSON | API response format |

</div>

## 📂 Project Structure

```text
build-a-personal-profile-app/
│
├── index.js
├── package.json
├── package-lock.json
└── README.md
```

## 🚀 Getting Started

### Installation

Clone the repository:

```bash
git clone https://github.com/fatima-rizwan/build-a-personal-profile-app.git
```

Navigate to the project directory:

```bash
cd build-a-personal-profile-app
```

Install dependencies:

```bash
npm install
```

Start the server:

```bash
npm start
```

The server will run on port `3000`.

## 🌐 API Endpoints

| Method | Endpoint | Description |
|:---:|:---:|:---|
| GET | `/` | Returns the homepage welcome message |
| GET | `/hobbies` | Returns personal hobbies |
| GET | `/skills` | Returns technical skills |
| GET | `/api/profile` | Returns profile information in JSON |

## 📡 API Response Example

**GET `/api/profile`**

```json
{
  "name": "Camper Bot",
  "hobbies": ["cycling", "boating", "guitar"],
  "skills": ["JavaScript", "Node.js", "Express.js"]
}
```

## 🎓 Certification

<div align="center">

**freeCodeCamp — Back End Development and APIs**

Completed as part of the certification curriculum.

</div>

---

<div align="center">

**Made with ❤️ by Fatima Rizwan**

[GitHub Profile](https://github.com/fatima-rizwan) · [Project Repository](https://github.com/fatima-rizwan/build-a-personal-profile-app)

</div>
