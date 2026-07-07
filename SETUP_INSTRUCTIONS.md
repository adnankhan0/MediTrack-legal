# Setup Instructions for MediTrack-legal Repository

## Quick Start

1. **Create a new public GitHub repository named `MediTrack-legal`**
   ```bash
   # On GitHub, create new repository: MediTrack-legal
   # Make it public, no README (we have one)
   ```

2. **Copy these files to the new repository**
   ```bash
   # In your local machine, create a new folder
   mkdir MediTrack-legal
   cd MediTrack-legal
   
   # Copy the 3 files from meditrack-legal-export:
   # - privacy-policy.html
   # - terms-of-service.html
   # - README.md
   ```

3. **Initialize and push to GitHub**
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Add legal documents"
   git branch -M main
   git remote add origin https://github.com/adnankhan0/MediTrack-legal.git
   git push -u origin main
   ```

4. **Enable GitHub Pages**
   - Go to repository Settings
   - Navigate to "Pages" section
   - Under "Source", select branch: `main`
   - Select folder: `/ (root)`
   - Click "Save"
   - Wait 1-2 minutes for deployment

5. **Your URLs will be:**
   ```
   Privacy Policy:
   https://adnankhan0.github.io/MediTrack-legal/privacy-policy.html
   
   Terms of Service:
   https://adnankhan0.github.io/MediTrack-legal/terms-of-service.html
   ```

6. **Update MediTrack app code** (Step 3) with these URLs

## Before Going Live

Update these placeholders in both HTML files:

- [ ] Replace `support@meditrack.app` with your actual email
- [ ] Update `January 1, 2027` to your actual launch date
- [ ] Verify all links work after GitHub Pages deploys

## Testing

Once GitHub Pages is live:
1. Open both URLs in a browser
2. Verify all styling renders correctly
3. Test on mobile device
4. Check all internal links work (privacy-policy.html ↔ terms-of-service.html)

## Google Play Console

Add Privacy Policy URL to:
- Store Listing → Store settings → Privacy Policy URL
- App Content → Data Safety form

## Questions?

See main MediTrack repository: https://github.com/adnankhan0/MediTrack
