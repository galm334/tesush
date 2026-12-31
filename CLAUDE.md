# tesush

A minimal Express app that tests a deployment to Render. It has one route, `/`, which returns a fixed text.

## Structure and key files

- `index.js`: the whole server. It listens on `PORT`, or on 3000.
- `package.json`: the only dependency is Express. There is no lockfile.
- `.github/workflows/deploy.yml`: deploys to Render.

## Commands

```sh
npm install
npm start     # http://localhost:3000
```

There are no tests and no lint.

## Take care

- **Each push to `main` deploys.** Use a branch and a pull request.
- This repository is public. Never commit a key: the Render key is the GitHub secret `RENDER_API_KEY`.
