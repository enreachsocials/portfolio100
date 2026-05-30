# Vercel Deployment Checklist

## 🚀 In 5 Steps to Production

### Step 1: Prepare Your Resend Account
- [ ] Go to https://resend.com/api-keys
- [ ] Copy your API Key
- [ ] For production: Verify your domain in Resend dashboard
  - Add DNS records (Resend will guide you)
  - Get your verified domain email (e.g., contact@yourdomain.com)

### Step 2: Push Code to GitHub
```bash
cd "C:\Users\ewago\OneDrive\Pulpit\PROJEKTY WEB\MY PORTFOLIO\verity-studio"
git init
git add .
git commit -m "Initial portfolio commit"
git remote add origin <your-github-url>
git push -u origin main
```

### Step 3: Create Vercel Project
1. Go to https://vercel.com/new
2. Click "Import Git Repository"
3. Paste your GitHub URL
4. Click "Import"
5. Vercel auto-detects Next.js ✅

### Step 4: Add Environment Variables
In the "Environment Variables" section, add:

| Variable | Value | Notes |
|----------|-------|-------|
| `RESEND_API_KEY` | `re_xxxxxxxxxxxx` | From https://resend.com/api-keys |
| `ADMIN_EMAIL` | `your@email.com` | Where you receive contact forms |
| `RESEND_FROM_EMAIL` | `onboarding@resend.dev` | For testing; use domain email in production |
| `NEXT_PUBLIC_APP_URL` | `https://yourdomain.com` | Your production URL |
| `NEXT_PUBLIC_SITE_NAME` | `Your Studio Name` | Appears in browser tab & metadata |

### Step 5: Deploy!
Click the **"Deploy"** button and wait **2-3 minutes** ✨

---

## ✅ What Gets Deployed

```
✓ Next.js 16 optimized build
✓ All 9 sections (Hero, Work, AI, Process, About, Testimonials, Contact, Footer)
✓ Multi-language support (English + Polish)
✓ Dark/Light theme switcher
✓ Contact form with email integration
✓ Fully responsive design
✓ Optimized animations
✓ SEO metadata
```

---

## 🧪 Testing Before Production

### Local Testing
```bash
# Build for production
npm run build

# Start production server
npm run start

# Open http://localhost:3000
```

### Test Checklist
- [ ] Hero section displays correctly
- [ ] Theme toggle (☀️/🌙) works
- [ ] Language toggle (EN/PL) works
- [ ] All sections load
- [ ] Contact form submits
- [ ] Responsive on mobile
- [ ] Animations are smooth

### Contact Form Testing
1. Fill in the contact form with test data
2. Submit
3. Check your email (ADMIN_EMAIL)
4. You should receive the inquiry within seconds

---

## 🔒 Security Checklist

- [ ] Never commit `.env.local` (it's in `.gitignore`)
- [ ] All secrets in Vercel Dashboard, not in code
- [ ] `RESEND_API_KEY` stays private (server-side only)
- [ ] No API keys in frontend code
- [ ] Contact form validates inputs

---

## 📊 Expected Performance

**Vercel Deployment Performance:**
- Page load: < 1 second
- Time to Interactive: < 2 seconds
- Lighthouse Score: 95+

---

## 🆘 If Something Goes Wrong

### "Deployment failed"
→ Check build logs in Vercel dashboard
→ Usually due to missing environment variables

### "Contact form not sending"
→ Verify `RESEND_API_KEY` is correct in Vercel
→ Check `RESEND_FROM_EMAIL` is valid
→ Make sure `ADMIN_EMAIL` is spelled correctly

### "Locale pages showing 404"
→ Redeploy the project (sometimes fixes routing)
→ Check that `/en` and `/pl` are in the routes

### "Styles not loading"
→ Clear Vercel cache: go to "Settings" → "Storage" → "Purge Cache"
→ Redeploy the project

---

## 📱 Post-Deployment

Once live, you can:
- [ ] Monitor analytics in Vercel Dashboard
- [ ] Check Core Web Vitals
- [ ] View deployment logs
- [ ] Set up preview branches for testing
- [ ] Configure custom domain

---

## 🎉 Congratulations!

Your premium portfolio is now **live on the internet**!

**Status**: 🟢 Production Ready
**Build**: ✅ Passing
**Type Safety**: ✅ 100% TypeScript
**Security**: ✅ All checks passing
**Performance**: ✅ Optimized

---

## 📚 Documentation

- `DEPLOYMENT.md` — Detailed deployment guide
- `DEPLOYMENT_FIXES.md` — What was fixed for production
- `README.md` — Project overview & local setup

---

**Questions?** Check `DEPLOYMENT.md` for troubleshooting section.

**Ready to go live?** → Deploy now! 🚀
