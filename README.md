# 🔐 Password Strength Checker

Checks password strength in the browser. The password is never sent or stored.

## 🚀 Live Demo
[Dakshjain2006.github.io/password-checker](https://Dakshjain2006.github.io/password-checker)

## ✨ Features
- Real-time 4-tier strength: Weak / Fair / Good / Strong
- 6-criteria checklist (length, uppercase, lowercase, number, symbol, 12+ chars)
- Animated colour-coded progress bars
- Password generator using the browser's secure random source, `crypto.getRandomValues()` (16 characters, all character classes)
- Show/hide password toggle
- Runs entirely in the browser. The only outside request is for the page's fonts

## 🛠 Tech Stack
HTML5 · CSS3 · Vanilla JavaScript · Regex

## 📁 Structure
```
password-checker/
├── index.html    ← Layout
├── style.css     ← Dark security theme
├── script.js     ← Regex analysis & generator
└── README.md
```

## ⚠ Limits
The score checks length and character types only. It does not detect common or leaked passwords, so `Password123!` still scores well.

---
Built by **Daksh Jain** · B.Tech CSAI, NSUT
