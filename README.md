pr-labeler-action/
├─ action.yml
├─ README.md
├─ index.js
├─ package.json
└─ .github/workflows/test-action.yml  (optionnel pour CI)
{
  "name": "pr-labeler-action",
  "version": "0.1.0",
  "main": "index.js",
  "dependencies": {
    "@actions/core": "^1.10.0",
    "@actions/github": "^5.1.0"
  }
}
name: "PR Labeler"
description: "Ajoute un label selon les fichiers modifiés dans la PR"
inputs:
  github_token:
    description: "GitHub token"
    required: true
runs:
  using: "node16"
  main: "index.js"
const core = require("@actions/core");
const github = require("@actions/github");

async function run() {
  try {
    const token = core.getInput("github_token", { required: true });
    const octokit = github.getOctokit(token);
    const context = github.context;

    if (!context.payload.pull_request) {
      core.info("Pas de PR détectée, sortie.");
      return;
    }

    const { number: prNumber } = context.payload.pull_request;
    const { owner, repo } = context.repo;

    // Récupère la liste des fichiers modifiés
    const files = await octokit.paginate(
      octokit.rest.pulls.listFiles,
      { owner, repo, pull_number: prNumber }
    );

    // Détermine le label
    let label = "area/other";
    const paths = files.map(f => f.filename);
    if (paths.some(p => p.startsWith("docs/"))) label = "area/docs";
    else if (paths.some(p => p.startsWith("src/") || p.endsWith(".py") || p.endsWith(".js"))) label = "area/src";

    // Ajoute le label
    await octokit.rest.issues.addLabels({
      owner, repo, issue_number: prNumber, labels: [label]
    });

    core.info(`Label ajouté: ${label}`);
  } catch (error) {
    core.setFailed(error.message);
  }
}

run();
name: Action CI
on: [push, pull_request]
jobs:
  node-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: 18
      - name: Install
        run: npm install
      - name: Lint (optional)
        run: npx eslint . || true
# PR Labeler Action

Usage (workflow example):

```yaml
on: pull_request
jobs:
  label:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: user/pr-labeler-action@v1
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}

---

# Comment déployer rapidement
- Pour le Python : push sur un repo, crée une branche `main`, GitHub Actions lancera le CI.
- Pour l'Action : push sur un repo, tagge `v1` (git tag v1 && git push --tags) pour l'utiliser via `uses: your-user/pr-labeler-action@v1`. N'oublie pas `npm publish` **si** tu veux la publier sur npm (non requis pour action).

---

Si tu veux que je génère directement les fichiers prêts à coller (ou que je fasse une version qui gère plus de cas — p.ex. multiple labels, config via fichier YAML, tests unitaires pour l'action), dis-moi lequel des deux tu veux approfondir et je t'écris tout le contenu complet et comment l'organiser.
