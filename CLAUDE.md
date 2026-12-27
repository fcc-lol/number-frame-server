# number-frame-server

Node server for the FCC number frame. The website (`number-frame-controller-client`, at 8888.fcc.lol) runs on the FCC server, but this server runs on Leo's personal server at number-frame-server.noshado.ws, under pm2 on port 3116.

## Deploying

Pushing to GitHub does NOT deploy. After every change, push to both places so they don't drift apart:

```
git remote add live leo@root.noshado.ws:services/number-frame-server   # once, if `git remote -v` doesn't show it
git push origin main   # GitHub (fcc-lol/number-frame-server)
git push live main     # deploys: installs packages and restarts the app
```

Check remote names with `git remote -v` first; in some checkouts `origin` is the live server.

Afterwards, check that https://number-frame-server.noshado.ws/get-current-question answers.

There is no GitHub Action on purpose. Other people are admins of the FCC repo, and a deploy key here would give them access to Leo's personal server. Don't add one.

## Things to know

- Plain HTTP must keep working. The frame's firmware (`number-frame-firmware`) connects to number-frame-server.noshado.ws on port 80 without HTTPS, so don't redirect HTTP to HTTPS or change the address without updating the frame.
- AI answers come from Claude, in `claude.js`. Don't use OpenAI.
- `.env` is only on the server and needs `ANTHROPIC_API_KEY` and `FCC_API_KEY`. Never commit it.
