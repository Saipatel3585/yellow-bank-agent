# Workflow 1 — triggerOTP

## Purpose
Triggers OTP verification for user authentication during the loan details flow.

## Flow Diagram
```
[ START ]
    |
[ API Node: triggerOTP_API ]
    |                    \
    | (Success)           | (Failure)
    |                     |
[ Set Variable ]     [ Message: Error ]
generatedOTP = otp       |
    |                 [ END ]
    |
[ Message: OTP Sent ]
    |
[ END — return generatedOTP ]
```

## API Configuration
```
Method:   POST
URL:      https://YOUR-NAME.free.beeceptor.com/triggerOTP
Headers:  Content-Type: application/json

Body:
{
  "phone": "{phone}",
  "dob": "{dob}"
}
```

## Variable Stored
```
Variable Name:   generatedOTP
Value:           {triggerOTP_API.response.otp}
Type:            String
```

## Success Message Sent to User
```
An OTP has been sent to your registered mobile number.
Please enter the OTP to continue.
```

## Failure Message
```
Sorry, we could not send an OTP at this time.
Please try again in a few minutes.
```

## OTP Values (Mock)
The mock API returns one of these predetermined OTP values:
- 1234
- 5678
- 7889
- 1209

## Notes
- OTP stored as String (not Number) to allow exact string comparison
- generatedOTP is compared against user input in the Banking Agent
- 3 attempts allowed before flow ends
