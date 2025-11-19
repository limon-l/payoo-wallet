# **Payoo-Wallet — Modern Digital Payment & E-Wallet System**

[🌐 Live Demo](https://limon-l.github.io/payoo-wallet/)
**Login Credentials (Demo Only):**

* **Phone Number:** `01000000000` (11 digits required)
* **Password:** `3939`

---

## ⚡ Overview

**Payoo-Wallet** is a secure, feature-rich digital wallet and payment solution offering seamless mobile payments, peer-to-peer transfers, bill payments, and transaction history tracking. Designed with modular architecture and scalable backend support, Payoo-Wallet fits both personal projects and enterprise-level fintech systems.

---

## 🚀 Core Features

### 🔐 **Account & Authentication**

* Secure login with phone number & password
* Token-based session management
* Encrypted user credential storage

### 💰 **Wallet Operations**

* Fund Top-up
* Withdraw to bank or agent
* Internal P2P transfer
* Real-time balance updates

### 📄 **Bill Payment & Purchases**

* Utility bills
* Mobile recharge
* Digital purchases
* Integrated Payoo gateway

### 📊 **Transaction History**

* View all transactions with status
* Filtering & category-based grouping
* Downloadable/printable digital receipts

### 🛡 **Security**

* OTP-based verification (future-ready)
* JWT authentication
* HTTPS-only communication
* Rate-limiting & anti-abuse mechanisms

---

## 🧩 Tech Stack

| Component              | Technologies                                     |
| ---------------------- | ------------------------------------------------ |
| **Frontend/Mobile UI** | Flutter, React Native, or Native iOS/Android     |
| **Backend API**        | Node.js / Java / Go (REST or gRPC)               |
| **Database**           | PostgreSQL / MySQL                               |
| **Authentication**     | JWT + OAuth2, SMS OTP (Twilio or local provider) |
| **Payment Gateway**    | Payoo Intermediate Platform                      |
| **Deployment**         | Docker, Nginx, Cloud Hosting                     |

---

## ⚙️ Installation & Setup

### **1️⃣ Prerequisites**

* Node.js ≥ 16 **or** Go ≥ 1.19
* PostgreSQL ≥ 12 / MySQL ≥ 8
* Flutter SDK / Android Studio / Xcode *(optional for mobile)*
* Git installed

---

### **2️⃣ Clone the Repository**

```bash
git clone https://github.com/limon-l/payoo-wallet.git
cd payoo-wallet
```

---

### **3️⃣ Backend Setup**

```bash
cd backend
cp .env.example .env
```

Update:

* Database credentials
* JWT secrets
* SMS provider keys
* Payoo API keys

Then run:

```bash
npm install        # Node.js
npm run migrate    # Apply DB migrations
npm start          # Start backend server
```

If using Go:

```bash
go mod tidy
go run main.go
```

Backend will run at:
👉 **[http://localhost:4000](http://localhost:4000)**

---

### **4️⃣ Frontend Setup**

```bash
cd ../frontend
npm install        # React/JS
npm run dev        # Start development server
```

or for Flutter:

```bash
flutter pub get
flutter run
```

---

## 🧪 Usage (Demo Guide)

1. Log in using the provided test credentials
2. Add funds or simulate balance top-up
3. Transfer wallet-to-wallet
4. Pay bills or recharge mobile
5. View transaction history with detailed status & filtering

---

## 🔒 Security Measures

* All sensitive user data encrypted
* JWT access tokens with expiration
* HTTPS-only backend communication
* OTP-based login (optional module)
* Anti-spam SMS rate limiting
* Logical validation during money movement
* No sensitive logs stored in server

---

## 🔄 Contributing

Contributions are welcome!
Follow these steps:

1. 🍴 **Fork** the repository
2. 🧷 Create a new branch:

   ```bash
   git checkout -b feature/my-new-feature
   ```
3. ✨ Commit your changes
4. 📬 Submit a **Pull Request** with clear description and screenshots

Please follow the project’s coding guidelines.

---

## 📌 Roadmap / To-Dos

* [ ] Add CI/CD (GitHub Actions / CircleCI)
* [ ] Full integration with Payoo Sandbox
* [ ] Multi-language support (EN, VN)
* [ ] Add push notifications
* [ ] Create iOS & Android release builds
* [ ] Add biometric authentication (Face ID / Fingerprint)

---

