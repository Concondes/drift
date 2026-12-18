# Drift

A start page with a built-in web browser. Pages load inside Drift tabs through
an Ultraviolet proxy that runs on your own server. Includes Movies (free legal
sources), Games (Snake, Memory match) and Settings.

Based on [Ultraviolet-App](https://github.com/titaniumnetwork-dev/Ultraviolet-App)
(AGPL-3.0). This project is under the same license; see LICENSE.

## Deploy on Render (free)

1. Put these files in a GitHub repository (keep the folder layout: `package.json`,
   `src/`, `public/`).
2. On render.com choose New > Web Service and select the repository.
3. Settings: Runtime Node, Build command `npm install`, Start command `npm start`,
   Instance type Free.
4. If the build complains about the Node version, add an environment variable
   `NODE_VERSION` with the value `24`.
5. Deploy, then open the `onrender.com` address Render gives you.

The free plan sleeps when idle, so the first load after a break takes up to a minute.

## Run on your own computer

```
npm install
npm start
```

Then open http://localhost:8080

## Notes

- Use the https address of your deployed server. The proxy needs https (or localhost).
- Some sites (sign-in pages, video sites, anything with strict bot checks) may not work through any web proxy.
- Only run this for your own use, and follow the rules of the network you are on.
