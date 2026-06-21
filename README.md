# CyberToolkit

**A Client-Side Security Utility & Cryptography Learning Lab**

CyberToolkit is a client-side-first security utility web application designed to be a "CyberChef-lite." I am building this project as part of my graduate studies to deeply explore and understand the mathematical and practical underpinnings of cryptography, encoding, and data security. 

Rather than just using black-box libraries, the goal of this project is to implement and study these algorithms step-by-step, documenting my learning process along the way.

## 🎓 Academic Focus
As a graduate student, understanding *how* an algorithm works is just as important as knowing *when* to use it. This project serves as a practical lab for:
- Exploring symmetric and asymmetric encryption (AES, RSA, legacy ciphers).
- Understanding hashing algorithms, hash identification, and password strength vectors.
- Implementing classical ciphers (Caesar, ROT13, Vigenère, XOR) and building brute-force cryptanalysis tools.
- Building a pure-function, offline-first application architecture that prioritizes privacy by ensuring sensitive data never leaves the browser.

## ✨ Core Features
The tool is designed with a strict **privacy-by-default** model. All core operations run entirely within the browser.

* **Encoding & Decoding:** Base64, Base32, Hex, URL encoding, HTML entities, and classical substitution ciphers.
* **Hashing & Integrity:** MD5, SHA families, BLAKE2/3, CRC32, HMAC generation, and password hashing (bcrypt, scrypt, Argon2). Includes file hashing and hash type identification.
* **Encryption & Cryptanalysis:** AES (CBC/GCM/ECB for educational comparison), DES, RSA keypair generation, and single-byte XOR brute-forcing.
* **Developer & Analysis Tools:** JWT inspection, X.509 certificate viewing, entropy calculation, and frequency analysis charts.
* **Offline Capabilities:** Designed to be compiled into a single downloadable HTML file for fully offline, air-gapped usage.

## 🏗️ Architecture & Stack
- **Frontend:** React (Vite) + Tailwind CSS
- **Core Cryptography:** Native Web Crypto API (SubtleCrypto)
- **Extended Cryptography (Legacy/Educational):** `crypto-js`, `node-forge`, `jose`
- **Design Pattern:** The engine relies on pure functions (`(input, params) => output`) to enable future operation chaining and pipelining.

## 🚀 Getting Started

To run the project locally:

1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```

*Note: This project is under active development as I continue my coursework and research.*
