# Workflow 3 — loanDetails (Dynamic Rich Media)

## Purpose
Fetches full loan details for the selected account and displays them as a
rich media card with a "Rate Our Chat" button that transfers to CSAT Agent.

## Flow Diagram
```
[ START — Input: selectedAccountId ]
    |
[ API Node: loanDetails_API ]
    |                    \
    | (Success)           | (Failure)
    |                     |
[ DRM Card Node ]    [ Message: Error ]
  Loan Details             |
  + Rate Our Chat btn   [ END ]
    |
[ END ]
```

## API Configuration
```
Method:   POST
URL:      https://YOUR-NAME.free.beeceptor.com/loanDetails
Headers:  Content-Type: application/json

Body:
{
  "loanAccountId": "{selectedAccountId}"
}
```

## Input Parameter
```
Parameter Name:   selectedAccountId
Type:             String
Required:         Yes
Source:           Postback value from getLoanAccounts card button click
```

## DRM Card Template
```
Title:   💳 Your Loan Details

Fields:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🔹 Loan Account ID:    {loanDetails_API.details.loanAccountId}
🔹 Tenure:             {loanDetails_API.details.tenure}
🔹 Interest Rate:      {loanDetails_API.details.interestRate}
🔹 Principal Pending:  {loanDetails_API.details.principalPending}
🔹 Interest Pending:   {loanDetails_API.details.interestPending}
🔹 Nominee:            {loanDetails_API.details.nominee}
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Button:
  Label:   ⭐ Rate Our Chat
  Type:    Agent Transfer
  Action:  Transfer to CSAT Agent
```

## Failure Message
```
I'm unable to retrieve your loan details right now.
Please try again in a few minutes.
```

## Notes
- selectedAccountId comes from the card button click in getLoanAccounts workflow
- "Rate Our Chat" button triggers agent transfer to CSAT Agent
- All 6 detail fields are displayed to the user
- Raw API errors are never shown to the user
