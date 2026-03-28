# getLoanAccounts Workflow

## Purpose
Fetches loan accounts from mock API and displays them as interactive DRM cards.

## Token Optimization — Projection Layer

The API returns 16 fields per account. Only 3 are passed to the LLM.

### Transformation Function Code:
```javascript
return new Promise(resolve => {
  const rawAccounts = ymLib.args.apiResponse.loanAccounts;

  // PROJECTION — discard 13 internal fields, keep only 3
  const cleanedAccounts = rawAccounts.map(account => ({
    loanAccountId: account.loanAccountId,
    loanType:      account.loanType,
    tenure:        account.tenureMonths + " months"
  }));

  data.variables.cleanedAccounts = cleanedAccounts;
  resolve(data);
});
```

## Fields Discarded (13 fields):
- principalAmount
- interestRate
- status
- originationDate
- maturityDate
- nextPaymentDate
- lastPaymentAmount
- outstandingBalance
- internalBankCode
- branchCode
- auditDate
- underwriterId
- collateralType

## Card Template:
- Title: {loanAccountId}
- Subtitle: {loanType} | Tenure: {tenure}
- Button: "Select This Account" → postback value = {loanAccountId}
