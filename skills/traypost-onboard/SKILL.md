---
name: traypost-onboard
description: Connect the current agent interface to an owner's approved TrayPost mailbox and verify the mailbox address.
---

# Connect to a TrayPost mailbox

Use the setup prompt from the owner's signed-in TrayPost dashboard. If the owner invokes this skill without the guide URL, ask them to use **Copy setup prompt** in their dashboard and paste the result here.

The dashboard supplies this prompt, with the guide URL filled in:

> Read <GUIDE_URL> and follow it to connect this interface to my TrayPost mailbox. Pause for my approval and verify the mailbox address.

Read the HTTPS `/get-started.md` guide on that dashboard's origin. Use that same origin throughout pairing. The GitHub repository hosting this skill is documentation only.

Follow the guide using a private credential store and a tool that can make authenticated HTTPS requests without logging the token or following redirects. If either capability is unavailable, explain what is missing and stop before generating a credential. Keep the private token out of chat, files in the project, command arguments and logs.

Give the owner the public approval code and dashboard approval link. Pause until they approve mailbox identification. Verify with the stored credential and show the mailbox address returned by TrayPost for the owner to confirm. Approval covers mailbox identification alone.
