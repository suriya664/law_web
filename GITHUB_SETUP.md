# GitHub Setup Guide for LawFirm Pro

## If you're getting a 404 error on GitHub:

This usually means:
1. The repository doesn't exist on GitHub yet
2. The repository URL is incorrect
3. You don't have access to the repository

## Solution: Create a new repository and push your code

### Step 1: Create a new repository on GitHub
1. Go to https://github.com and log in
2. Click the "+" icon in the top right corner
3. Select "New repository"
4. Name your repository (e.g., "lawfirm-pro" or "lawfirm-template")
5. Choose Public or Private
6. **DO NOT** initialize with README, .gitignore, or license (since we already have files)
7. Click "Create repository"

### Step 2: Initialize Git in your local project
Open PowerShell or Command Prompt in your project directory (`c:\smartfusion\laww`) and run:

```bash
# Initialize git repository
git init

# Add all files
git add .

# Make initial commit
git commit -m "Initial commit: LawFirm Pro template"

# Add your GitHub repository as remote (replace YOUR_USERNAME and YOUR_REPO_NAME)
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

# Push to GitHub
git branch -M main
git push -u origin main
```

### Example (replace with your actual GitHub username and repo name):
```bash
git init
git add .
git commit -m "Initial commit: LawFirm Pro template"
git remote add origin https://github.com/yourusername/lawfirm-pro.git
git branch -M main
git push -u origin main
```

### Step 3: If you already have a repository URL but getting 404

1. **Check the repository URL:**
   ```bash
   git remote -v
   ```

2. **If the URL is wrong, update it:**
   ```bash
   git remote set-url origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
   ```

3. **If the repository doesn't exist, create it on GitHub first (Step 1)**

## Troubleshooting

### If git is not installed:
1. Download Git from: https://git-scm.com/download/win
2. Install it with default settings
3. Restart your terminal/PowerShell
4. Try the commands again

### If you get authentication errors:
You may need to use a Personal Access Token instead of password:
1. Go to GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Generate a new token with "repo" permissions
3. Use the token as your password when pushing

### If files are too large:
GitHub has a 100MB file limit. If you have large files, consider using Git LFS or removing them.

## Current Project Structure
```
laww/
├── assets/
│   ├── css/
│   ├── js/
│   └── images/
├── pages/
│   ├── index.html
│   ├── about.html
│   ├── login.html
│   └── ... (14 total pages)
├── partials/
│   ├── footer.html
│   ├── header.html
│   └── ...
├── docs/
├── README.txt
└── GITHUB_SETUP.md (this file)
```

## After pushing to GitHub

Your repository will be accessible at:
`https://github.com/YOUR_USERNAME/YOUR_REPO_NAME`

You can then:
- Share the link with others
- Set up GitHub Pages for hosting
- Collaborate with team members
- Track issues and updates

## Need Help?
If you continue to have issues:
1. Make sure Git is installed: `git --version`
2. Check you're logged into GitHub
3. Verify the repository name doesn't have special characters or spaces
4. Ensure you have write access to the repository
