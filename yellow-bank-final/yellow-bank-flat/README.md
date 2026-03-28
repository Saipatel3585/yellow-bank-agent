# 🏦 Yellow Bank Agent — AI Banking Chatbot

> Built on **Yellow.ai** platform as part of the Agentic AI Assignment for the Solution Engineer role.

---

## 📌 Project Overview

The **Yellow Bank Agent** is a conversational AI banking assistant that allows users to securely view their loan details through a multi-step authenticated flow.

### 🔗 Live Bot Link
👉 **[Click here to chat with Yellow Bank Agent](#)** ← *(Replace with your actual bot URL)*

---

## 🏗️ Architecture

```
User
 │
 ▼
Super Agent (Yellow Bank)
 │
 ├──► Banking Agent ◄─── Main loan details flow
 │         │
 │         ├──► triggerOTP Workflow
 │         ├──► getLoanAccounts Workflow (DRM)
 │         └──► loanDetails Workflow (DRM)
 │
 └──► CSAT Agent ◄─── Feedback & ratings
```

---

## ✅ Features Implemented

| Feature | Status |
|---|---|
| Intent Recognition (loan details) | ✅ Done |
| Phone Number Collection & Validation | ✅ Done |
| Date of Birth Collection & Validation | ✅ Done |
| OTP Trigger via Mock API | ✅ Done |
| OTP Verification (3 attempts) | ✅ Done |
| Loan Accounts Display (DRM Cards) | ✅ Done |
| Token Optimization / Projection Layer | ✅ Done |
| Loan Details Display (DRM Quick Reply) | ✅ Done |
| Rate Our Chat → CSAT Agent | ✅ Done |
| Wrong Number → Slot Reset | ✅ Done |
| Non-English Language Restriction | ✅ Done |
| API Failure Handling | ✅ Done |
| Invalid Phone/DOB Validation | ✅ Done |
| CSAT Agent (Good/Average/Bad) | ✅ Done |

---

## 🤖 Agents

### 1. Super Agent
- Master orchestrator
- English-only restriction
- Routes to Banking Agent or CSAT Agent

### 2. Banking Agent
- Handles full loan details flow
- Multi-step authentication
- Slot reset on wrong number
- OTP verification with retry logic

### 3. CSAT Agent
- Collects rating: Good / Average / Bad
- Collects optional feedback comment
- Triggered by "Rate Our Chat" button

---

## 🔄 Workflows

### Workflow 1 — triggerOTP
```
START → API Call (Beeceptor /triggerOTP) → Store OTP in variable → Return OTP
```
- Calls mock OTP API
- Returns one of: 1234, 5678, 7889, 1209
- Stores result in `generatedOTP` variable

### Workflow 2 — getLoanAccounts (DRM)
```
START → API Call → Token Optimization Function → Display Cards → END
```
- Calls mock API returning 16-field JSON
- **Projection Layer** strips to 3 fields only (loanAccountId, loanType, tenure)
- Displays interactive loan account cards
- Button value contains loanAccountId for selection

### Workflow 3 — loanDetails (DRM)
```
START → API Call (with selectedAccountId) → Display Details Card → Rate Our Chat button → END
```
- Passes selected account ID to API
- Displays full loan details
- "Rate Our Chat" button transfers to CSAT Agent

---

## ⭐ Token Optimization — Projection Layer

**Problem:** getLoanAccounts API returns 16 fields per account including internal bank codes, audit dates, underwriter IDs etc. Sending all this to the LLM wastes tokens and risks hallucination.

**Solution:** A transformation function that acts as a middleware/projection layer:

```javascript
return new Promise(resolve => {
  const rawAccounts = ymLib.args.apiResponse.loanAccounts;

  // Keep ONLY 3 fields — discard 13 internal fields
  const cleanedAccounts = rawAccounts.map(account => ({
    loanAccountId: account.loanAccountId,
    loanType:      account.loanType,
    tenure:        account.tenureMonths + " months"
  }));

  data.variables.cleanedAccounts = cleanedAccounts;
  resolve(data);
});
```

**Fields discarded:** `principalAmount`, `interestRate`, `status`, `originationDate`, `maturityDate`, `nextPaymentDate`, `lastPaymentAmount`, `outstandingBalance`, `internalBankCode`, `branchCode`, `auditDate`, `underwriterId`, `collateralType`

**Result:** ~80% token reduction. Clean, relevant data only.

---

## 🌐 Mock APIs (Beeceptor)

### API 1 — POST /triggerOTP
**Response:**
```json
{
  "status": "success",
  "otp": "1234",
  "message": "OTP generated successfully"
}
```

### API 2 — POST /getLoanAccounts
Returns dynamic faker data with 16 fields per loan account (intentionally large for token optimization demo).

**Key fields returned:**
```json
{
  "loanAccounts": [
    {
      "loanAccountId": "uuid",
      "loanType": "Home Loan",
      "tenureMonths": 36,
      "...13 other internal fields...": "..."
    }
  ]
}
```

### API 3 — POST /loanDetails
**Request:** `{ "loanAccountId": "selected-id" }`

**Response:**
```json
{
  "status": "success",
  "details": {
    "loanAccountId": "LA001",
    "tenure": "20 years",
    "interestRate": "8.5%",
    "principalPending": "35,00,000",
    "interestPending": "12,45,000",
    "nominee": "Priya Sharma"
  }
}
```

---

## 🔀 Edge Cases Handled

### 1. Wrong Phone Number
If user says "that's my old number" / "wrong number" / "different number":
- Clears `phone` slot
- Clears `dob` slot  
- Retains intent (loan details)
- Restarts from phone collection immediately

### 2. Wrong OTP
- Attempt 1: "Incorrect OTP. Please try again."
- Attempt 2: "Incorrect OTP. Please try again."
- Attempt 3: "Too many incorrect attempts. Please try again later." → Flow ends

### 3. API Failure
- Shows user-friendly error message
- Never exposes raw technical errors

### 4. Non-English Input
- Detects non-English language
- Responds: "I can only assist you in English. Please write in English."

### 5. Invalid Phone Format
- Validates 10-digit format
- Re-prompts if invalid

---

## 💬 Sample Conversation Flow

```
User:  "I want to check my loan details"
Bot:   "Please enter your registered mobile number."
User:  "9876543210"
Bot:   "Please enter your Date of Birth in DD/MM/YYYY format."
User:  "01/01/1990"
Bot:   "An OTP has been sent to your registered mobile number. Please enter the OTP."
User:  "1234"
Bot:   [Shows loan account cards — LA001 Home Loan, LA002 Personal Loan]
User:  [Clicks LA001]
Bot:   [Shows full loan details card with Rate Our Chat button]
User:  [Clicks Rate Our Chat]
Bot:   "Thank you for banking with Yellow Bank! Rate your experience:"
       [Good] [Average] [Bad]
User:  [Clicks Good]
Bot:   "Thank you for your feedback! Have a great day. 😊"
```

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Yellow.ai | AI Agent Platform |
| Beeceptor | Mock API hosting |
| JavaScript | Workflow transformation functions |
| Yellow.ai DRM | Dynamic Rich Media cards |

---

## 📁 Repository Structure

```
yellow-bank-agent/
│
├── README.md                          ← Project overview (this file)
├── prompts/
│   ├── super_agent_prompt.txt         ← Super Agent system prompt
│   ├── banking_agent_prompt.txt       ← Banking Agent system prompt
│   └── csat_agent_prompt.txt         ← CSAT Agent system prompt
├── workflows/
│   ├── triggerOTP.md                  ← Workflow 1 description
│   ├── getLoanAccounts.md             ← Workflow 2 + token optimization
│   └── loanDetails.md                ← Workflow 3 description
└── mock-apis/
    ├── triggerOTP_response.json       ← Mock API response
    ├── getLoanAccounts_response.json  ← Mock API response
    └── loanDetails_response.json     ← Mock API response
```

---

## 👨‍💻 Submitted By
- **Role Applied:** Solution Engineer — Yellow.AI
- **Platform:** NxtWave
- **Bot Name:** `<Your Name> Yellow Bank Agent`
