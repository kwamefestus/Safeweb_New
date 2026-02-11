
# SafeWeb Ghana - Digital Safety & Smart Internet Use

**Subject Area:** IT245 Foundations of Multimedia and Web Design
**Target Audience:** University students in Ghana
**Purpose:** Educate users on safe internet habits with clear sections, examples, and multimedia.

## Deployment on GitHub Pages

This project is configured for **static export**.

### 1. Resetting Git (Optional)
If you want to clear your git history and start fresh, run these commands in your terminal:
```bash
rm -rf .git
git init
git add .
git commit -m "Initial commit"
```

### 2. Build the project
Run the following command to generate the `/out` folder:
```bash
npm run build
```

### 3. Deploy to GitHub
- Create a new repository on GitHub.
- Push your code to the `main` branch.
- Go to **Settings > Pages**.
- Under **Build and deployment**, set **Source** to "GitHub Actions".
- Select the **Next.js** template provided by GitHub to automate the deployment.

## How to Run Locally
1. Ensure you have [Node.js](https://nodejs.org/) installed.
2. Install dependencies: `npm install`
3. Start the development server: `npm run dev`
4. Open [http://localhost:9002](http://localhost:9002) in your browser.
