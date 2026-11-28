# Math Practice Lab

A client-side React + TypeScript practice app based on the supplied college algebra study guide. It includes topic practice, randomized questions, matrix and linear-system exercises, one-variable inequality entry, an interactive number line, a coordinate-plane point/line editor, an exam mode, and local progress tracking.

## Run locally

1. Install [Node.js](https://nodejs.org/) (LTS).
2. Open a terminal in this project folder.
3. Install dependencies:

   ```bash
   npm install
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open the local URL printed by Vite (usually `http://localhost:5173`).

## Build for deployment

```bash
npm run build
```

The production site is generated in `dist/`. You can deploy that folder with GitHub Pages, Netlify, or Vercel. For GitHub Pages, configure the repository's Pages source to use a GitHub Actions workflow that builds with `npm ci` and `npm run build`, then publishes `dist/`.

## Publish to GitHub

1. Create a new empty repository on GitHub.
2. Extract this project ZIP.
3. In a terminal, move into the extracted `math-exam-github` folder and run:

   ```bash
   git init
   git add .
   git commit -m "Create Math Practice Lab"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
   git push -u origin main
   ```

Replace the remote URL with your repository's URL.

## Notes and current scope

- No paid API or backend is required. Progress is stored in the browser's `localStorage` on the device/browser being used.
- Matrix answers are entered as comma-separated row-major values; systems as `x, y`.
- The coordinate editor lets you place two points to define a candidate boundary line and choose line style/shading. It is a functional starter graphing workspace, not yet a full pan/drag polygon-shading engine.
- The first version includes all 14 study-guide topic labels, but some advanced categories share simpler generated exercise formats. The exam mode is a practice simulator rather than a proctored or exact instructor exam.
- Review and verify generated questions before relying on them for a graded assessment. This is an educational practice tool, not a replacement for your course materials.
