# Deployment Checklist

Use this checklist to make sure everything is set up correctly.

## ☐ Pre-Deployment

- [ ] Download/extract the portfolio-site folder
- [ ] Review the Figma designs to confirm the look matches
- [ ] Gather your project images (screenshots, photos, mockups)
- [ ] Write your resume content
- [ ] Prepare your project descriptions

## ☐ GitHub Setup

- [ ] Create GitHub account (if needed)
- [ ] Create new repository
- [ ] Upload all files from portfolio-site folder
- [ ] Verify all files uploaded correctly

## ☐ Netlify Deployment

- [ ] Create Netlify account
- [ ] Connect to GitHub repository
- [ ] Deploy site
- [ ] Site is live and accessible
- [ ] Custom domain added (optional)

## ☐ CMS Setup

- [ ] Enable Netlify Identity
- [ ] Set registration to "Invite only"
- [ ] Enable Git Gateway
- [ ] Invite yourself as a user
- [ ] Set your password via email
- [ ] Can access /admin successfully
- [ ] Can log into the CMS

## ☐ Content Setup

### Resume
- [ ] Navigate to /admin → Pages → Resume
- [ ] Replace sample content with your real resume
- [ ] Format with ## for headings
- [ ] Publish changes
- [ ] Verify resume page shows your content

### Contact Info
- [ ] Navigate to /admin → Pages → Contact Info
- [ ] Add your email
- [ ] Add LinkedIn (optional)
- [ ] Add phone (optional)
- [ ] Update intro text
- [ ] Publish changes
- [ ] Verify contact page shows your info

### Projects
- [ ] Delete sample PME project (or keep as template)
- [ ] Add Project 1:
  - [ ] Title added
  - [ ] Slug created (lowercase, no spaces)
  - [ ] Short description written
  - [ ] Thumbnail uploaded
  - [ ] Hero image uploaded
  - [ ] Full description written
  - [ ] Order set (1)
  - [ ] Published = ON
  - [ ] Changes published
- [ ] Add Project 2 (repeat above steps)
- [ ] Add Project 3 (repeat above steps)
- [ ] Verify all projects show on homepage
- [ ] Click each project to verify detail pages work

## ☐ Testing

### Desktop Testing
- [ ] Homepage loads correctly
- [ ] Navigation works (all links)
- [ ] Project cards display properly
- [ ] Clicking project opens detail page
- [ ] Resume page displays
- [ ] Contact page displays
- [ ] Contact form can be submitted
- [ ] Images load correctly
- [ ] Animations work smoothly

### Mobile Testing
- [ ] Open site on phone
- [ ] Homepage looks good
- [ ] Navigation is accessible
- [ ] Project cards are readable
- [ ] Project detail pages work
- [ ] Resume is readable
- [ ] Contact form works
- [ ] Images display properly

### Cross-Browser Testing
- [ ] Test in Chrome
- [ ] Test in Safari (if Mac/iOS)
- [ ] Test in Firefox (optional)
- [ ] Test in Edge (optional)

## ☐ Polish & Optimization

- [ ] All images are compressed/optimized
- [ ] All text has been proofread
- [ ] Links are working (LinkedIn, email, etc.)
- [ ] Contact form has been tested
- [ ] Spelling/grammar checked
- [ ] "LLC" replaced with your name/brand (if desired)
- [ ] Colors match your brand (if customized)
- [ ] Favicon added (optional)

## ☐ SEO & Sharing

- [ ] Update meta description in content/settings.json
- [ ] Test sharing on LinkedIn (preview looks good)
- [ ] Test sharing on Twitter/X (preview looks good)
- [ ] Google Search Console setup (optional)
- [ ] Analytics added (optional)

## ☐ Launch!

- [ ] Share on LinkedIn
- [ ] Add to resume
- [ ] Add to email signature
- [ ] Share with friends/colleagues
- [ ] Submit to portfolio directories (optional)

## ☐ Ongoing Maintenance

- [ ] Add new projects as you complete them
- [ ] Update resume every 6 months
- [ ] Keep contact info current
- [ ] Check for broken links monthly
- [ ] Monitor analytics (if enabled)

---

## Troubleshooting Reference

If something isn't working, check these common issues:

**CMS won't load:**
- Identity enabled in Netlify?
- Git Gateway enabled?
- User invited and password set?

**Projects don't show:**
- Published toggle ON in CMS?
- Waited 1-2 minutes after publishing?
- projects/index.json exists?

**Images broken:**
- Uploaded via CMS (not manually)?
- Correct file paths in JSON?
- Images under 5MB?

**Site not deploying:**
- All files committed to GitHub?
- Netlify connected to correct repo?
- Check Netlify deploy logs for errors

---

**Date Completed:** _______________

**Site URL:** _______________

**Admin URL:** _______________/admin

**Notes:**




---

Once everything is checked off, you're done! 🎉
