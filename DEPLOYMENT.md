# Quick Deployment Guide

## GitHub Pages Deployment (Recommended)

### Step-by-Step Instructions

1. **Create a GitHub Repository**
   ```bash
   # Go to https://github.com/new
   # Repository name: le-sultan-presentation
   # Description: MySultan Guest App Presentation
   # Public or Private: Your choice
   # Click "Create repository"
   ```

2. **Upload Files**

   **Option A: Using GitHub Web Interface**
   - Click "uploading an existing file"
   - Drag and drop all files from the `publish-le-sultan` folder
   - Maintain the folder structure (especially the `Projects/` folder)
   - Commit changes

   **Option B: Using Git Command Line**
   ```bash
   cd publish-le-sultan
   git init
   git add .
   git commit -m "Initial commit: Le Sultan presentation"
   git branch -M main
   git remote add origin https://github.com/yourusername/le-sultan-presentation.git
   git push -u origin main
   ```

3. **Enable GitHub Pages**
   - Go to repository Settings
   - Click on "Pages" in the left sidebar
   - Under "Source", select "Deploy from a branch"
   - Select branch: `main`
   - Select folder: `/ (root)`
   - Click "Save"

4. **Wait for Deployment**
   - GitHub will build and deploy your site (usually takes 1-2 minutes)
   - A message will appear: "Your site is live at https://yourusername.github.io/le-sultan-presentation/"

5. **Visit Your Published Site**
   - Click the URL provided or visit: `https://yourusername.github.io/le-sultan-presentation/`

## Alternative: Netlify Deployment

1. Go to https://app.netlify.com/drop
2. Drag and drop the entire `publish-le-sultan` folder
3. Your site will be live immediately with a random URL
4. You can customize the URL in site settings

## Alternative: Vercel Deployment

1. Install Vercel CLI: `npm install -g vercel`
2. Navigate to the folder: `cd publish-le-sultan`
3. Run: `vercel`
4. Follow the prompts
5. Your site will be deployed instantly

## Testing Before Publishing

Open `index.html` in your browser to test locally:
- Right-click on `index.html`
- Select "Open with" → Your web browser
- Test all slides and interactions

## Troubleshooting

### Images Not Loading
- Ensure the `Projects/Le-Sultan-App/photos/` folder structure is maintained
- Check that all image files are present
- Verify file names match exactly (case-sensitive)

### Fonts Not Loading
- Requires internet connection for Google Fonts
- If offline, fonts will fall back to system defaults

### Page Not Found (404)
- Wait 2-3 minutes after enabling GitHub Pages
- Clear browser cache
- Check repository settings to ensure Pages is enabled

## Updating the Presentation

To update the presentation after initial deployment:

1. Make changes to `index.html`
2. Commit and push changes:
   ```bash
   git add index.html
   git commit -m "Update presentation"
   git push
   ```
3. GitHub Pages will automatically rebuild (1-2 minutes)

## Custom Domain (Optional)

To use a custom domain (e.g., `presentation.lesultan.com`):

1. Add a `CNAME` file with your domain name
2. Configure DNS settings with your domain provider
3. Enable "Enforce HTTPS" in GitHub Pages settings

## Performance Tips

- The page is optimized and loads quickly
- All images are compressed appropriately
- No heavy JavaScript frameworks used
- Works well on mobile devices

## Share Your Presentation

Once deployed, you can share the URL:
- Via email
- QR code (generate at https://www.qr-code-generator.com/)
- Social media
- Embedded in other websites (using iframe)

---

**Need Help?**
- GitHub Pages documentation: https://docs.github.com/en/pages
- Netlify documentation: https://docs.netlify.com/
- Vercel documentation: https://vercel.com/docs
