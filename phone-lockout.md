# Account locked again after a password change

**Help desk training lab · Resolved in about 10 minutes**

The user changed their password and kept getting locked out. I needed to find out what was still trying the old password. Unlocking the account alone would have left the same problem in place.

## What I found

I traced the repeated sign-in failures to the mail app on the user's phone. It still had the old password saved and kept trying to sync.

## What I changed

I unlocked the training account in Active Directory and updated the saved credentials in the phone's mail app. I checked both places the user needed to work.

| Check | Result |
| --- | --- |
| Sign in to Windows with the current password | Successful |
| Open Microsoft 365 email | Successful |

I recorded the cause, fix and checks in the ticket. The question I'd ask first on the next call is **“What else is signed in with that account?”**
