---
name: traypost-onboard
description: Pair the current agent interface with a ready TrayPost mailbox and verify its address with the owner's approval.
---

# Verify a TrayPost mailbox

Use the setup prompt copied from the owner's signed-in [TrayPost dashboard](https://traypost.vercel.app/account#interface-setup). If it is missing, ask the owner to choose **Copy setup prompt** and paste it here.

1. Check that this environment can generate and store a private token in a credential store and use it in an authenticated HTTPS request with redirects disabled. The token must stay out of chat, project files, command arguments and logs. If a capability is missing, name it and stop before generating a token.
2. Read the HTTPS `/get-started.md` guide on the dashboard's origin. Follow its pairing protocol and keep authenticated requests on that origin.
3. Give the owner the public approval code and dashboard approval link. Pause until the owner approves mailbox identification and their mailbox is ready.
4. Verify the mailbox using the stored token. On success, show the returned address and ask the owner to confirm it matches their mailbox. On failure, follow the guide's recovery instructions. Report success only after TrayPost returns the address.

Pairing grants permission to identify the approved mailbox. Sending email and running tasks require separate capabilities.
