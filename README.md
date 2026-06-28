# 🔐 Cybersecurity Internship – Week 2
## Implementing Security Measures

This repository contains the deliverables for **Week 2** of my Cybersecurity Internship at **DevelopersHub Corporation**.

The objective of this phase was to strengthen the security of a web application by implementing secure coding practices and improving authentication and data protection mechanisms.

---

# 📌 Project Overview

During Week 2, I focused on fixing the vulnerabilities identified in Week 1 by implementing industry-standard security measures.

The following improvements were made:

- ✅ Input Validation & Sanitization
- ✅ Password Hashing using Bcrypt
- ✅ JWT-Based Authentication
- ✅ HTTP Security Headers using Helmet.js

---

# 🛡️ Security Measures Implemented

### ✅ Input Validation

- User inputs were validated using **Validator.js**.
- Invalid email formats were rejected.
- Empty fields were prevented.
- Password validation rules were enforced.

---

### ✅ Password Hashing

Passwords were secured using **Bcrypt** before being stored.

Benefits:

- Passwords are never stored in plain text.
- Improved protection against database compromise.
- Added password salting for stronger security.

---

### ✅ JWT Authentication

JSON Web Tokens (JWT) were implemented to secure user authentication.

Features:

- Secure login sessions
- Token generation after successful authentication
- Protected API endpoints
- Unauthorized access prevention

---

### ✅ Helmet.js Security Headers

Helmet.js was added to improve HTTP security by enabling security headers that help protect against common web attacks.

Examples include:

- Content Security Policy (CSP)
- X-Frame-Options
- X-Content-Type-Options

---

# 📂 Repository Contents

```
Week2/
│
├── Week 2 Documentation Findings.pdf
└── Week 2 Security Report.pdf
```

---

# 🧰 Technologies Used

- Node.js
- Express.js
- Validator.js
- Bcrypt
- JSON Web Token (JWT)
- Helmet.js

---

# 🎯 Learning Outcomes

During this week, I gained practical experience in:

- Secure input validation
- Password encryption
- Authentication using JWT
- Implementing HTTP security headers
- Secure web application development

---

# 📄 Documentation

This repository contains:

- Week 2 Documentation Findings
- Week 2 Security Report

---

# 👩‍💻 Author

**Nimrah**

Cybersecurity Intern | DevelopersHub Corporation

---

⭐ Thank you for visiting this repository!
