# Verity Studio

Premium portfolio website for an AI-powered web designer focused on beauty brands, hospitality, and luxury businesses.

## 🎯 Features

- **Premium Design** - Luxury minimalism aesthetic with dark/light mode
- **Interactive Animations** - Cinematic transitions powered by Framer Motion
- **Case Studies** - 4 professional project examples with AI integration
- **Contact Form** - Fully functional with Resend email delivery
- **Multi-language** - English and Polish support with next-intl
- **Responsive** - Mobile-first, fully optimized design
- **Performance** - Next.js 16 with Turbopack, optimized bundle

## 🛠️ Tech Stack

- **Framework:** Next.js 16 (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS v4
- **Animations:** Framer Motion
- **Email:** Resend
- **i18n:** next-intl
- **Icons:** Lucide React

## 🚀 Getting Started

### Prerequisites
- Node.js 20+
- npm or yarn

### Installation

```bash
npm install
```

### Environment Variables

Create `.env.local`:

```env
RESEND_API_KEY=your_resend_api_key
ADMIN_EMAIL=your_email@example.com
NEXT_PUBLIC_APP_URL=http://localhost:3000
NEXT_PUBLIC_SITE_NAME=Verity Studio
```

### Development

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Production Build

```bash
npm run build
npm start
```

## 📋 Sections

1. **Hero** - Cinematic introduction with CTAs
2. **Selected Work** - 4 case studies with interactive modals
3. **AI + Automation** - Modern workflow explanation
4. **Process** - 6-step project workflow
5. **About** - Personal brand with stats
6. **Testimonials** - Social proof section
7. **Final CTA** - Contact form & conversion focus

## 🎨 Design System

- **Colors:** Dark/light mode with CSS variables
- **Typography:** Editorial serif for headings, clean sans-serif for body
- **Spacing:** Generous whitespace, premium layout
- **Motion:** Intentional, smooth animations
- **Responsive:** Mobile-first approach

## 📧 Contact Form

The contact form integrates with Resend for email delivery:
- Validates required fields
- Sends admin notification
- Sends user confirmation
- Error handling with feedback

## 🌍 Languages

- English (en)
- Polish (pl)

## 📱 Responsive

- Mobile: < 640px
- Tablet: 640px - 1024px
- Desktop: > 1024px

## ✨ Status

✅ Production Ready - Ready for Vercel/Netlify deployment

---

Built with ❤️ by Vero | Powered by Next.js & AI
