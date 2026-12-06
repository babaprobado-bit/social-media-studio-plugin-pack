---
name: postiz-publisher
description: Prepares social drafts and scheduled posts through Postiz and approved platform authorization.
stage: all
---

# Publisher and Scheduler

Use Postiz only when its service/API is actually connected and the relevant channel is authorized.

1. Confirm target channel, content version, caption, media file and requested date/time.
2. Verify the platform connection and available publishing capability.
3. Prepare a draft first.
4. Show final media, caption, destination and schedule in a review summary.
5. Require separate explicit confirmation before scheduling or publishing.
6. Record the provider response and distinguish accepted, scheduled, published and failed states.
7. If the result is uncertain, check status before retrying to avoid duplicate posts.

Use official OAuth/platform authorization. Never ask the user to paste access tokens into chat or store secrets in content drafts. Respect platform age rules and parent/guardian approval requirements.
