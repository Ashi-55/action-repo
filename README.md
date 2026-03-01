# action-repo

This repo is just to trigger GitHub events.

Nothing special code here.
This is the repo where I do:

- push
- create pull request
- merge pull request

Those events will hit my webhook app.

---

## Why this repo?

When I push or create PR here,
GitHub sends a webhook to my Flask app.

So this repo is only for triggering events.

---

## Webhook Setup

Go to:

Settings → Webhooks → Add webhook

Add:

Payload URL:
https://your-ngrok-url/webhook

Content type:
application/json

Events:
- Push
- Pull requests

Save.

---

## How I test

### Push test

git add .
git commit -m "test push"
git push origin main


### Pull Request test

1. Create new branch
2. Push branch
3. Open PR
4. Merge PR

Then I check my webhook app.
