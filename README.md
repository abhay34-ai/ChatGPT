

# 🤖 ChatGPT-Style Web App (HTML/CSS/JS+react + Gemini)

A lightweight Chat UI built with **vanilla HTML, CSS, and JavaScript** that generates responses using **Google Gemini**.

> ⚠️ **Security note:** putting your Gemini API key in the browser is **not safe**. Use the **Recommended (secure)** setup below with a tiny Node/Express proxy so your key stays on the server.

---

## ✨ Features

* Simple chat interface (user + AI bubbles)
* Typing indicator & scroll-to-bottom
* Works with plain HTML/CSS/JS (no build tools)
* Optional streaming via server proxy

---

## 🗂️ Folder Structure

```
chatgpt-gemini-vanilla/
│── public/
│   ├── index.html
│   ├── style.css
│   └── app.js
└── server/              # (recommended) secure proxy
    ├── index.js
    └── .env             # GEMINI_API_KEY goes here
```

---

## 🔑 Get a Gemini API Key

1. Open Google AI Studio → create an API key
2. Keep it secret; **never commit it** to GitHub

---
``


## 👤 Author

**Abhay Thakre**
Portfolio: [https://abhay-portfolio-34.vercel.app/](https://abhay-portfolio-34.vercel.app/)
LinkedIn: [https://www.linkedin.com/in/abhay-thakre-a402b1370/](https://www.linkedin.com/in/abhay-thakre-a402b1370/)
Email: [thakreabhay450@gmail.com](mailto:thakreabhay450@gmail.com)

---

need this dropped into a `README.md` file or want me to generate the folder/files for you?
