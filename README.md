RDGCC About Page (Astro + Sanity CMS)
A modern, fully content-driven recreation of the About page for RightDirect Growth Consulting (RDGCC). 
Built with Astro for lightning-fast performance and Sanity CMS for flexible content management.

Every major section of the page from team statistics to SEO metadatai s managed dynamically through Sanity Studio and rendered seamlessly on the frontend.

Project Links
Live Demo: 

Sanity Studio: https://rdgcc-about.sanity.studio/

GitHub Repository:

Tech Stack
Frontend: Astro 7.x, Tailwind CSS, JavaScript

CMS: Sanity CMS, Portable Text 

Utilities: Sanity Image URL Builder

Key Features
100% Content-Driven: All text, lists, images, and metadata can be updated directly from Sanity Studio without changing code.

Optimized Images: Responsive image loading and automatic focal-point cropping powered by Sanity’s Image Pipeline.

Portable Text Integration: Rich text content rendered with clean semantic HTML.

SEO & Social Sharing: Dynamic title, description, Open Graph tags, and Twitter Card metadata configured per document.

Performance & Accessibility: Built with semantic HTML structure, proper contrast, descriptive alt tags, and accessible form controls.

Graceful Degradation: Built-in fallbacks to prevent site breakage if API calls or image sources fail.

Project Structure
Plaintext
src/
├── components/
│   ├── Hero.astro
│   ├── Intro.astro
│   ├── Stats.astro
│   ├── Specialities.astro
│   ├── Commitments.astro
│   ├── OfficeInfo.astro
│   ├── Contact.astro
│   └── Seo.astro
│
├── lib/
│   └── sanity.js         # Sanity client setup & fetch queries
│
├── pages/
│   └── about.astro      # Core About page route
    └── index.astro         
│
├── styles/
│   └── global.css        # Tailwind styles & overrides
│
└── sanity/               # Sanity Studio schemas & configuration

Sanity Schema Overview
The CMS is configured with modular document and object schemas for easy content updates:

Hero & Intro: Main headline, subheadings, and lead copy.

Stats & Specialties: Dynamic list items with titles, counts, and descriptions.

Commitments & Office Info: Core values and physical office location details.

Contact Section: Form text and introductory copy.

SEO Settings: Dedicated fields for metadata titles, descriptions, and share images.

Local Development Setup
1. Prerequisites
Ensure you have Node.js (v18+ recommended) installed.

2. Clone & Install
Bash
git clone <repository-url>
cd <repository-folder>
npm install

3. Environment Setup
Create a .env file in the root directory:

Code snippet
PUBLIC_SANITY_PROJECT_ID=your_project_id
PUBLIC_SANITY_DATASET=production
PUBLIC_SANITY_API_VERSION=2025-07-01

4. Run Development Servers
Start Astro Frontend:
Bash
npm run dev

Start Sanity Studio:
Bash
cd sanity
npm run dev

Build & Deployment
To generate a static/production build of the Astro application:

Bash
npm run build
To preview the production build locally:

Bash
npm run preview

Development Notes & Assumptions
Scope Focus: The scope of this project was focused specifically on recreating the About page template and setup. Shared global components like the main header navigation and footer were excluded.

Form Behavior: The Contact section includes a complete, accessible form UI. Active backend submission/handling was kept out of scope as specified in the project requirements.

Ideas for Future Enhancements:
Add dynamic routing to support multi-page content using shared Sanity schemas.

Connect the Contact form to a serverless backend service (e.g., Web3Forms, Formspree, or an Astro API route).

Write automated end-to-end tests using Playwright.

Set up preview modes in Sanity for real-time draft previews in Astro.

Author
Sobika B

