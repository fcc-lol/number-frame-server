# Number Frame Server

Identifier: number-frame-server

Created: Mon 15 Sep 2025 02:01:59 PM EDT

## Notes

New questions are answered by Claude (the model is set in `claude.js`). `.env` needs `ANTHROPIC_API_KEY` and `FCC_API_KEY`.

Pushing to GitHub does not deploy this app. To deploy, push to the server's own copy of the repo as well:

```
git remote add live leo@root.noshado.ws:services/number-frame-server   # once
git push origin main   # GitHub
git push live main     # deploys and restarts the app
```
