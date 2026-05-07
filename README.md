# 🛡️ Ultimate Guide to Finding Leaked API Keys & Secrets

This repository is a comprehensive resource for security professionals and researchers to identify hardcoded API keys, tokens, and secrets in public repositories. It combines **GitHub Search Dorks** with **Advanced Regular Expressions (Regex)**.

---

## 🔍 The Search Logic
To find a secret, we combine three elements:
`[Path Filter] AND [Variable Name] AND [Secret Signature]`

### 1. Common File Paths (`path:`)
Secrets are most commonly leaked in these extensions:
`.env`, `.json`, `.yml`, `.yaml`, `.config`, `.conf`, `.txt`, `.log`, `.xml`, `.properties`, `.sql`, `.bak`

### 2. Common Variable Names (`Keynames`)
Search for these terms to find where keys are assigned:
`api_key`, `access_token`, `secret_key`, `auth_token`, `app_secret`, `bearer`, `private_key`

---

## 🚀 Service-Specific Search Guide

### ☁️ Cloud & AI Infrastructure

#### **Google / Gemini / Firebase**
*   **Logic:** Almost all Google services use the `AIza` prefix.
*   **GitHub Dork:** `(path:*.env OR path:*.json) AND "GEMINI_API_KEY" AND AIza`
*   **Regex:** `/AIza[0-9A-Za-z\-_]{35}/`

#### **OpenAI (ChatGPT)**
*   **Logic:** Standard keys start with `sk-`. Newer project keys start with `sk-proj-`.
*   **GitHub Dork:** `path:*.env AND "openai" AND "sk-"`
*   **Regex:** `/sk-[a-zA-Z0-9]{48}/` or `/sk-proj-[A-Za-z0-9_\-]{48,}/`

#### **Amazon Web Services (AWS)**
*   **Logic:** `AKIA` are long-term keys, `ASIA` are temporary tokens.
*   **GitHub Dork:** `(path:*.aws/credentials) OR (AKIA AND secret_key)`
*   **Regex:** `/(AKIA|ASIA|AROA|AIDA)[0-9A-Z]{16}/`

---

### 💬 Communication & Social

#### **Slack**
*   **Logic:** Slack tokens use specific prefixes: `xoxb-` (Bot), `xoxp-` (User), `xoxs-` (Server).
*   **GitHub Dork:** `path:*.json AND "xoxb-" AND "slack"`
*   **Regex:** `/xox[baprs]-[0-9a-zA-Z]{10,48}/`

#### **Twitter (X)**
*   **Logic:** Uses a specific format for OAuth and Bearer tokens.
*   **GitHub Dork:** `"twitter" AND "secret_key" AND [1-9][0-9]`
*   **Regex:** `/[1-9][0-9]+-[0-9a-zA-Z]{40}/`

#### **Telegram**
*   **Logic:** Bot tokens follow a numerical prefix followed by `AA`.
*   **GitHub Dork:** `"Telegram" AND "Bot" AND [0-9]:AA`
*   **Regex:** `/[0-9]+:AA[0-9A-Za-z\-_]{33}/`

---

### 💳 Payments & E-Commerce

#### **Stripe**
*   **Logic:** Restricted keys start with `rk_live_`, Secret keys start with `sk_live_`.
*   **GitHub Dork:** `"stripe" AND "sk_live_"`
*   **Regex:** `/[sr]k_live_[0-9a-zA-Z]{24}/`

#### **Shopify**
*   **Logic:** Tokens use prefixes like `shpat_` (Access Token) or `shpss_` (Shared Secret).
*   **GitHub Dork:** `"shopify" AND (shpat OR shpss)`
*   **Regex:** `/shpat_[a-fA-F0-9]{32}/`

#### **PayPal / Braintree**
*   **Logic:** Looks for production access tokens.
*   **GitHub Dork:** `"access_token$production$"`
*   **Regex:** `/access_token\$production\$[0-9a-z]{16}\$[0-9a-f]{32}/`

---

### 🛠️ Developer Tools & DevOps

#### **GitHub Tokens**
*   **Logic:** `ghp_` (Personal), `gho_` (OAuth), `ghu_` (User), `ghs_` (Server).
*   **GitHub Dork:** `"ghp_" AND "github_token"`
*   **Regex:** `/ghp_[a-zA-Z0-9]{36}/`

#### **Heroku**
*   **Logic:** Uses a UUID-style 32-character hex format.
*   **GitHub Dork:** `path:*.env AND "HEROKU_API_KEY"`
*   **Regex:** `/[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}/`

#### **PyPI (Python)**
*   **Logic:** Uses a very long prefix for upload tokens.
*   **GitHub Dork:** `"pypi-AgEIcHlwaS5vcmc"`
*   **Regex:** `/pypi-AgEIcHlwaS5vcmc[A-Za-z0-9-_]{50,1000}/`

---

## ⚡ Advanced Search Modifiers
Use these on GitHub to narrow down your results:

*   **Search by Organization:** `org:microsoft "AIza"`
*   **Search by User:** `user:octocat "sk-"`
*   **Exclude certain results:** `NOT "placeholder" NOT "example"`
*   **Combine everything:** `org:target-org "API_KEY" path:*.env`

---

## ⚠️ Ethical & Security Note
*   **Authorized Use Only:** This guide is for educational and security auditing purposes only. Accessing unauthorized accounts is illegal.
*   **Secret Scanning:** Most platforms (GitHub, OpenAI, Google) have automated scanners. Many keys found using these methods may already be revoked.
*   **Protection:** To protect your own code, use `.gitignore` for `.env` files and utilize **Secret Management** tools like AWS Secrets Manager or HashiCorp Vault.

---
