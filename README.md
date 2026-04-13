# Tarun Singh Tomar — Portfolio Website

A professional personal portfolio website for Tarun Singh Tomar, MSc Marketing postgraduate at Ulster University, Belfast. Built with Next.js 14, TypeScript, Tailwind CSS, and Framer Motion.

---

## Tech Stack

- **Framework:** Next.js 14 (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS
- **Animations:** Framer Motion
- **Icons:** Lucide React
- **Font:** Inter (via Google Fonts / next/font)

---

## Getting Started

### Prerequisites

- Node.js 18+ installed
- npm, yarn, or pnpm

### Install & Run

```bash
# Navigate to the project folder
cd portfolio

# Install dependencies
npm install

# Start the development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Project Structure

```
portfolio/
├── public/
│   ├── favicon.svg                   # Site favicon
│   └── cv-tarun-singh-tomar.pdf      # ← Replace with your actual CV
├── src/
│   ├── app/
│   │   ├── layout.tsx                # Root layout, SEO metadata, fonts
│   │   ├── page.tsx                  # Main page (assembles all sections)
│   │   └── globals.css               # Global styles & Tailwind utilities
│   ├── components/
│   │   ├── Navigation.tsx            # Sticky header + mobile menu
│   │   ├── Hero.tsx                  # Hero section with CTAs
│   │   ├── About.tsx                 # About me + quick info + seeking
│   │   ├── Experience.tsx            # Work history timeline
│   │   ├── Skills.tsx                # Skills grid by category
│   │   ├── Projects.tsx              # Project cards with expandable case studies
│   │   ├── Certifications.tsx        # Certification cards
│   │   ├── Learning.tsx              # What I'm learning section
│   │   ├── Education.tsx             # Education timeline
│   │   ├── Contact.tsx               # Contact section + CTA
│   │   └── Footer.tsx                # Simple footer
│   └── lib/
│       └── data.ts                   # ← ALL CONTENT LIVES HERE — edit this file
```

---

## How to Edit Content

All text content (bio, experience, skills, projects, etc.) is stored in a single file:

```
src/lib/data.ts
```

Open it and update the relevant sections. No component code needs to change for content edits.

### Key fields to update:

| Section | What to change |
|---|---|
| `personal` | Name, email, phone, LinkedIn, location |
| `about.bio` | Biographical paragraphs |
| `about.seeking` | Roles you're targeting |
| `experience` | Job titles, companies, bullet points |
| `skills` | Skill categories and items |
| `projects` | Project titles, summaries, insights |
| `certifications` | Cert names, providers, status |
| `learning` | What you're learning |
| `education` | Degrees and institutions |

---

## Adding Your CV

1. Export your CV as a PDF
2. Name the file: `cv-tarun-singh-tomar.pdf`
3. Replace the placeholder in `public/cv-tarun-singh-tomar.pdf`

The download button in the navigation and hero will automatically link to it.

---

## Build for Production

```bash
npm run build
npm start
```

---

## Deployment

### Vercel (Recommended — Free)

1. Push the project to a GitHub repository
2. Go to [vercel.com](https://vercel.com) and sign in with GitHub
3. Click **"New Project"** and import your repository
4. Vercel will detect Next.js automatically — click **Deploy**
5. Your site will be live at `https://your-project.vercel.app`

To use a custom domain (e.g. `tarunsinghtomar.com`):
- Go to your Vercel project → Settings → Domains
- Add your domain and follow the DNS instructions

### Netlify

```bash
npm run build
# Upload the .next folder, or connect via GitHub in the Netlify dashboard
```

---

## SEO

SEO metadata is configured in `src/app/layout.tsx`:
- Page title and description
- Open Graph tags (for LinkedIn/social sharing)
- Twitter card metadata
- Keywords array
- Robots directives

Update the `metadataBase` URL to your actual domain once deployed.

---

## Customisation Tips

- **Colours:** The primary green accent is `#1B4D3E`. Find and replace in `globals.css` and components to change the palette.
- **Fonts:** Change the font in `src/app/layout.tsx` (the `Inter` import from `next/font/google`).
- **Sections:** Add or remove sections in `src/app/page.tsx` by adding/removing component imports.
- **Animation speed:** Adjust `duration` values in each component's `FadeIn` helper.

---

## Licence

Personal use only. All content © Tarun Singh Tomar.
