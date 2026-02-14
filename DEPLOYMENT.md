# Deploy to GitHub Pages

## Quick Setup Instructions

### 1. Create a GitHub Repository
1. Go to [GitHub](https://github.com) and create a new repository
2. Name it whatever you want (e.g., `minecraft-hub`)
3. Keep it public (required for free GitHub Pages)
4. Don't initialize with README, .gitignore, or license

### 2. Upload Files
You have two options:

#### Option A: Using GitHub Web Interface (Easiest)
1. In your new repository, click "uploading an existing file"
2. Drag and drop ALL files from the `github-pages` folder
3. Commit the changes

#### Option B: Using Git (Command Line)
```bash
# Navigate to the github-pages folder
cd path/to/github-pages

# Initialize git
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit"

# Add your GitHub repository as remote
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git

# Push to GitHub
git branch -M main
git push -u origin main
```

### 3. Enable GitHub Pages
1. Go to your repository Settings
2. Click on "Pages" in the left sidebar
3. Under "Source", select "Deploy from a branch"
4. Select branch: `main` (or `master`)
5. Select folder: `/ (root)`
6. Click "Save"

### 4. Wait and Access
- GitHub will build and deploy your site (takes 1-5 minutes)
- Your site will be available at: `https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/`
- Check the Pages section in Settings to see the URL

## Files Included

- `index.html` - Main HTML file
- `assets/` - CSS and JavaScript files
- `favicon.png` - Website icon
- `scripts/` - Additional scripts (if any)

## Important Notes

- All files MUST be uploaded to GitHub for the site to work properly
- The site is completely static and will work on GitHub Pages without any server
- You can update files anytime by pushing changes to the repository
- GitHub Pages is free for public repositories

## Troubleshooting

**Site not loading?**
- Make sure all files were uploaded correctly
- Check that GitHub Pages is enabled in Settings
- Wait a few minutes after first deployment
- Clear your browser cache

**404 Error?**
- Verify the URL matches: `https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/`
- Make sure `index.html` is in the root directory

**CSS/JS not loading?**
- Ensure the `assets/` folder was uploaded with all its contents
- Check browser console for errors (F12)

## Need Help?
- GitHub Pages Documentation: https://docs.github.com/en/pages
- GitHub Support: https://support.github.com
