# 🛡️ Ultimate Guide to Finding Leaked API Keys & Secrets

This repository is a professional-grade handbook for identifying hardcoded credentials in public repositories. It combines advanced GitHub search syntax ("Dorks") with precise Regular Expressions (Regex) to help security researchers and OSINT professionals find and secure leaked secrets.

---

## 🛠️ The "Mega-Dork" Structure

Each query below is built using a "Universal Filter" that scans over **20 file extensions** and **13 common variable names** to maximize results while minimizing false positives.

**The Universal Base Filter:**
`(path:*.xml OR path:*.json OR path:*.properties OR path:*.sql OR path:*.txt OR path:*.log OR path:*.tmp OR path:*.backup OR path:*.bak OR path:*.enc OR path:*.yml OR path:*.yaml OR path:*.toml OR path:*.ini OR path:*.config OR path:*.conf OR path:*.cfg OR path:*.env OR path:*.envrc OR path:*.prod OR path:*.secret OR path:*.private OR path:*.key) AND (access_key OR secret_key OR access_token OR api_key OR apikey OR api_secret OR apiSecret OR app_secret OR application_key OR app_key OR appkey OR auth_token OR authsecret)`

---

## 🚀 Ready-to-Use Mega Dorks (Copy & Paste)

### 1. OpenAI (GPT-4 / ChatGPT)
*   **Target:** `sk-` (User) and `sk-proj-` (Project) keys.
```text
(path:*.xml OR path:*.json OR path:*.properties OR path:*.sql OR path:*.txt OR path:*.log OR path:*.tmp OR path:*.backup OR path:*.bak OR path:*.enc OR path:*.yml OR path:*.yaml OR path:*.toml OR path:*.ini OR path:*.config OR path:*.conf OR path:*.cfg OR path:*.env OR path:*.envrc OR path:*.prod OR path:*.secret OR path:*.private OR path:*.key) AND (access_key OR secret_key OR access_token OR api_key OR apikey OR api_secret OR apiSecret OR app_secret OR application_key OR app_key OR appkey OR auth_token OR authsecret) AND ("sk-" AND (openai OR gpt))
```

### 2. Google / Gemini / GCP
*   **Target:** Google Cloud Platform, YouTube, Maps, and Gemini keys.
```text
(path:*.xml OR path:*.json OR path:*.properties OR path:*.sql OR path:*.txt OR path:*.log OR path:*.tmp OR path:*.backup OR path:*.bak OR path:*.enc OR path:*.yml OR path:*.yaml OR path:*.toml OR path:*.ini OR path:*.config OR path:*.conf OR path:*.cfg OR path:*.env OR path:*.envrc OR path:*.prod OR path:*.secret OR path:*.private OR path:*.key) AND (access_key OR secret_key OR access_token OR api_key OR apikey OR api_secret OR apiSecret OR app_secret OR application_key OR app_key OR appkey OR auth_token OR authsecret) AND (AIza AND Google)
```

### 3. GitHub Tokens
*   **Target:** Personal Access Tokens, OAuth, and Server-to-Server tokens.
```text
(path:*.xml OR path:*.json OR path:*.properties OR path:*.sql OR path:*.txt OR path:*.log OR path:*.tmp OR path:*.backup OR path:*.bak OR path:*.enc OR path:*.yml OR path:*.yaml OR path:*.toml OR path:*.ini OR path:*.config OR path:*.conf OR path:*.cfg OR path:*.env OR path:*.envrc OR path:*.prod OR path:*.secret OR path:*.private OR path:*.key) AND (access_key OR secret_key OR access_token OR api_key OR apikey OR api_secret OR apiSecret OR app_secret OR application_key OR app_key OR appkey OR auth_token OR authsecret) AND (("ghp_" OR "gho_" OR "ghu_" OR "ghs_" OR "ghr_") AND (Github OR OAuth))
```

### 4. Slack Tokens & Webhooks
*   **Target:** Bot/User tokens (`xoxb`, `xoxp`) and Incoming Webhooks.
```text
(path:*.xml OR path:*.json OR path:*.properties OR path:*.sql OR path:*.txt OR path:*.log OR path:*.tmp OR path:*.backup OR path:*.bak OR path:*.enc OR path:*.yml OR path:*.yaml OR path:*.toml OR path:*.ini OR path:*.config OR path:*.conf OR path:*.cfg OR path:*.env OR path:*.envrc OR path:*.prod OR path:*.secret OR path:*.private OR path:*.key) AND (access_key OR secret_key OR access_token OR api_key OR apikey OR api_secret OR apiSecret OR app_secret OR application_key OR app_key OR appkey OR auth_token OR authsecret) AND ((xox OR "hooks.slack.com") AND Slack)
```

### 5. Stripe API Keys
*   **Target:** Live Secret (`sk_live`) and Restricted (`rk_live`) keys.
```text
(path:*.xml OR path:*.json OR path:*.properties OR path:*.sql OR path:*.txt OR path:*.log OR path:*.tmp OR path:*.backup OR path:*.bak OR path:*.enc OR path:*.yml OR path:*.yaml OR path:*.toml OR path:*.ini OR path:*.config OR path:*.conf OR path:*.cfg OR path:*.env OR path:*.envrc OR path:*.prod OR path:*.secret OR path:*.private OR path:*.key) AND (access_key OR secret_key OR access_token OR api_key OR apikey OR api_secret OR apiSecret OR app_secret OR application_key OR app_key OR appkey OR auth_token OR authsecret) AND (("sk_live_" OR "rk_live_") AND Stripe)
```

### 6. AWS Credentials (IAM & STS)
*   **Target:** Long-term Access Key ID (`AKIA`) and Session Keys (`ASIA`).
```text
(path:*.xml OR path:*.json OR path:*.properties OR path:*.sql OR path:*.txt OR path:*.log OR path:*.tmp OR path:*.backup OR path:*.bak OR path:*.enc OR path:*.yml OR path:*.yaml OR path:*.toml OR path:*.ini OR path:*.config OR path:*.conf OR path:*.cfg OR path:*.env OR path:*.envrc OR path:*.prod OR path:*.secret OR path:*.private OR path:*.key) AND (access_key OR secret_key OR access_token OR api_key OR apikey OR api_secret OR apiSecret OR app_secret OR application_key OR app_key OR appkey OR auth_token OR authsecret) AND ((AKIA OR ASIA) AND (AWS OR Amazon))
```

### 7. Shopify App Access
*   **Target:** Admin, Public, and Custom App tokens.
```text
(path:*.xml OR path:*.json OR path:*.properties OR path:*.sql OR path:*.txt OR path:*.log OR path:*.tmp OR path:*.backup OR path:*.bak OR path:*.enc OR path:*.yml OR path:*.yaml OR path:*.toml OR path:*.ini OR path:*.config OR path:*.conf OR path:*.cfg OR path:*.env OR path:*.envrc OR path:*.prod OR path:*.secret OR path:*.private OR path:*.key) AND (access_key OR secret_key OR access_token OR api_key OR apikey OR api_secret OR apiSecret OR app_secret OR application_key OR app_key OR appkey OR auth_token OR authsecret) AND (("shpss_" OR "shpat_" OR "shpca_" OR "shppa_") AND Shopify)
```

### 8. Square OAuth & Access Tokens
```text
(path:*.xml OR path:*.json OR path:*.properties OR path:*.sql OR path:*.txt OR path:*.log OR path:*.tmp OR path:*.backup OR path:*.bak OR path:*.enc OR path:*.yml OR path:*.yaml OR path:*.toml OR path:*.ini OR path:*.config OR path:*.conf OR path:*.cfg OR path:*.env OR path:*.envrc OR path:*.prod OR path:*.secret OR path:*.private OR path:*.key) AND (access_key OR secret_key OR access_token OR api_key OR apikey OR api_secret OR apiSecret OR app_secret OR application_key OR app_key OR appkey OR auth_token OR authsecret) AND (("sq0atp-" OR "sq0csp-") AND (square OR OAuth))
```

### 9. SendGrid & Mailgun (Email Services)
```text
(path:*.xml OR path:*.json OR path:*.properties OR path:*.sql OR path:*.txt OR path:*.log OR path:*.tmp OR path:*.backup OR path:*.bak OR path:*.enc OR path:*.yml OR path:*.yaml OR path:*.toml OR path:*.ini OR path:*.config OR path:*.conf OR path:*.cfg OR path:*.env OR path:*.envrc OR path:*.prod OR path:*.secret OR path:*.private OR path:*.key) AND (access_key OR secret_key OR access_token OR api_key OR apikey OR api_secret OR apiSecret OR app_secret OR application_key OR app_key OR appkey OR auth_token OR authsecret) AND ((SG OR key-) AND (sendgrid OR mailgun))
```

### 10. Twilio API Keys
```text
(path:*.xml OR path:*.json OR path:*.properties OR path:*.sql OR path:*.txt OR path:*.log OR path:*.tmp OR path:*.backup OR path:*.bak OR path:*.enc OR path:*.yml OR path:*.yaml OR path:*.toml OR path:*.ini OR path:*.config OR path:*.conf OR path:*.cfg OR path:*.env OR path:*.envrc OR path:*.prod OR path:*.secret OR path:*.private OR path:*.key) AND (access_key OR secret_key OR access_token OR api_key OR apikey OR api_secret OR apiSecret OR app_secret OR application_key OR app_key OR appkey OR auth_token OR authsecret) AND (SK AND Twilio)
```

---

## 🔬 Advanced Regex Cheat Sheet

If you are using tools like **Gitleaks**, **TruffleHog**, or **SecretLint**, use these patterns for precision:

| Service | Pattern |
| :--- | :--- |
| **Anthropic** | `sk-ant-api03-[a-zA-Z0-9_\-]{93,}` |
| **Cloudflare** | `[A-Za-z0-9_\-]{40}` (Token) or `[0-9a-f]{37}` (Global) |
| **npm** | `npm_[A-Za-z0-9]{36}` |
| **Telegram** | `[0-9]+:AA[0-9A-Za-z\-_]{33}` |
| **Discord Webhook** | `https://discord\.com/api/webhooks/[0-9]+/[A-Za-z0-9\-_]+` |
| **Private Keys** | `-----BEGIN ((EC\|PGP\|DSA\|RSA\|OPENSSH) )?PRIVATE KEY-----` |

---

## ⚡ Pro Tips for Researchers
1.  **Narrow by Organization:** Add `org:TargetCompany` to the query.
2.  **Filter by Date:** Add `pushed:>2026-01-01` to find fresh leaks.
3.  **Find Hidden Files:** Secrets are often in files like `.npmrc` or `.dockercfg`.
4.  **Check Dockerfiles:** Many developers pass secrets in Docker `ENV` commands.

---

## ⚖️ Security & Ethical Disclaimer
This repository is for **security auditing and educational purposes only**. Using these queries to access data without authorization is illegal. If you find a secret belonging to a company, please report it responsibly via their Bug Bounty program or security contact.

**To protect yourself:** Use secret scanning in your CI/CD pipeline and never commit `.env` files.
