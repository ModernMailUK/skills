---
description: "Post a real paper letter through ModernMail: quote first, order only after a yes"
argument-hint: "[file] to [name and postal address]"
---

Post a letter with ModernMail, following the `modernmail-letters` skill from start to finish.

What the user asked for: $ARGUMENTS

If that does not name both a document and a full postal address, ask for whichever is missing before doing anything else.

Keep to the skill's rules: show the total, the postage service and each recipient's name and address, then wait for a clear yes before placing the order. Never ask for, print or repeat the API key. Say so if the response shows this is the sandbox.
