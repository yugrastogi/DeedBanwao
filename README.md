# DeedBanwao

<p align="center">
  <img src="public/deedbanwao-brand.png" alt="DeedBanwao Brand" width="220" />
</p>

<h3 align="center">Paper Sahi Toh Property Sahi.</h3>

<p align="center">
  Property Registration, Deed Drafting & Documentation Assistance in Meerut.
</p>

<p align="center">
  <a href="https://deedbanwao.com">Live Website</a> ·
  <a href="https://github.com/yugrastogi/DeedBanwao">GitHub Repository</a>
</p>

---

## About

**DeedBanwao** is a property documentation and deed drafting assistance website based in Meerut, Uttar Pradesh.

The platform aims to simplify the process of property documentation by helping individuals understand their documentation requirements, explore different types of deeds, and receive assistance throughout the documentation and registration process.

From drafting property-related documents to circle rate evaluation, stamp duty calculation, e-stamp guidance, and registration assistance, DeedBanwao brings multiple documentation services together through one accessible platform.

The website is designed to make property-related documentation easier to understand and navigate, while providing direct communication channels for customers.

### Project Information

| Attribute | Details |
|---|---|
| Project | DeedBanwao |
| Website | https://deedbanwao.com |
| Repository | https://github.com/yugrastogi/DeedBanwao |
| Location | Meerut, Uttar Pradesh, India |
| Project Type | Business Website |
| Application Type | Frontend Web Application |
| Architecture | Component-based React application |
| Deployment Platform | Vercel |

---

## Features

### 1. Property Documentation Services

The website provides information about 24 property documentation and related services, organized into three categories.

#### Deed Drafting

1. Sale Deed
2. Gift Deed
3. Agreement to Sell
4. Will
5. General Power of Attorney (GPA)
6. Special Power of Attorney (SPA)
7. Release / Relinquishment Deed
8. Partition Deed
9. Family Settlement
10. Lease / Rent Agreement
11. Indemnity Bond
12. Trust Deed
13. Correction Deed
14. Supplementary Deed
15. Other Property Related Deeds

#### Property Documentation Assistance

16. Document Checking
17. Requirement Identification
18. e-Stamp Guidance
19. Execution Assistance
20. Registration Assistance

#### Other Documentation Services

21. Circle Rate Valuation
22. Non-Encumbrance Certificate
23. Certified Copy of Registered Document
24. Deed Search

### 2. Interactive Service Cards

- Services are displayed using reusable React components.
- Services are organized into three categories.
- Each service includes a title, description, icon and service information.
- Initially, six services are displayed.
- Visitors can expand the section to explore all 24 services.
- Clicking a service card scrolls the visitor to the homepage enquiry form.

### 3. Quick Enquiry Form

The homepage includes a dedicated enquiry form.

**Form fields:**
- Name
- Phone number
- Requirement
- Additional message

Available requirement options:
- Deed Drafting
- Registration Assistance
- Legal Consultation
- Property Papers Check
- Other

On submission, the form prepares a WhatsApp message containing the submitted information and opens a WhatsApp conversation with DeedBanwao.

The form does not currently store submissions in a database.

### 4. Documentation Process

The website explains the customer journey through four stages:

| Step | Stage | Description |
|---|---|---|
| 01 | Tell Us Your Requirement | Share the documentation requirement through WhatsApp or a phone call. |
| 02 | Receive a Rough Estimate | Understand the approximate cost and next steps. |
| 03 | Share Documents & Approve Draft | Provide the required documents and review the prepared draft. |
| 04 | Registry Process | Receive guidance regarding the final documentation and registration process. |

### 5. Why DeedBanwao

A dedicated section communicates four principles:

- **Clear Communication:** Understanding requirements and explaining the process.
- **Careful Documentation:** Reviewing available papers and relevant details.
- **A Transparent Process:** Making each stage easier to understand.
- **Personal Guidance:** Providing assistance throughout the documentation journey.

### 6. Frequently Asked Questions

The website includes an interactive FAQ section covering:

- Deed drafting without registration assistance.
- Required documents.
- Reviewing a deed before registration.
- Witness requirements.
- Searching previously registered deeds.
- Expected documentation costs.
- Office visits.
- Documentation timelines.
- Different documentation requirements.
- Services outside Meerut.

The FAQ accordion allows visitors to expand individual questions and read their answers.

### 7. Contact Page

A dedicated contact page provides:

- Business phone number.
- Email address.
- Office location.
- Direct WhatsApp communication.
- Click-to-call functionality.
- Google Maps location link.

**Business Location:**

48 Godwin Estate, Roorkee Road, Meerut, Uttar Pradesh – 250001.

### 8. Associate Advocate Enquiry

The website includes a dedicated associate advocate request form accessible through the navigation area.

The form collects:

- Name
- Phone number
- Email address
- Working area
- Bar Council Enrollment Number
- Short introduction

The working-area options currently include Meerut, Sardhana and Mawana.

Upon submission, the information is formatted into an email draft addressed to DeedBanwao.

### 9. Responsive Navigation

The navigation system includes:

- Fixed desktop navbar.
- Responsive mobile navigation.
- Active navigation indicator.
- Smooth section navigation.
- Direct phone and WhatsApp actions.
- Associate advocate request section.
- Mobile menu animations.

### 10. Floating Contact Actions

The homepage includes floating communication shortcuts:

- WhatsApp.
- Direct phone call.

These remain accessible while browsing the homepage and are hidden on the dedicated contact page.

### 11. Animations and Interactions

GSAP is used for interface animations.

Implemented interactions include:

- Homepage hero entrance animation.
- Page transitions between routes.
- Mobile navigation slide animations.
- Service card reveal animations.
- Smooth service section expansion and collapse.
- Interactive FAQ accordion.

### 12. SEO Implementation

The website includes several search-engine optimization elements:

- Page-specific document titles.
- Meta descriptions.
- Canonical URLs.
- Open Graph metadata.
- Twitter/X sharing metadata.
- Geographic metadata.
- Organization structured data.
- LocalBusiness structured data.
- WebSite structured data.
- Favicon configuration.
- `robots.txt`.
- XML sitemap.

SEO metadata is configured around property documentation and deed drafting services in Meerut.

---

## Technology Stack

DeedBanwao is built using React and Vite with a component-based frontend architecture.

| Technology | Version / Role |
|---|---|
| React | 19.2.8 — UI development |
| React DOM | 19.2.8 — DOM rendering |
| Vite | 8.2.2 — Development and build tooling |
| JavaScript | ES Modules |
| Tailwind CSS | 4.3.3 — Styling |
| React Router DOM | 7.18.3 — Client-side routing |
| GSAP | 3.15.0 — Animations |
| React Icons | 5.7.0 — Icons |

### Development Tools

| Package | Purpose |
|---|---|
| ESLint | Code linting |
| @eslint/js | JavaScript linting rules |
| eslint-plugin-react-hooks | React Hooks linting |
| eslint-plugin-react-refresh | React Fast Refresh support |
| @vitejs/plugin-react | React integration with Vite |
| @tailwindcss/vite | Tailwind CSS integration with Vite |

---

## Application Architecture

DeedBanwao follows a component-based architecture where the application is divided into reusable UI components, page-level components and supporting data files.

### Application Structure

```text
Browser
   |
   v
React Application
   |
   v
React Router
   |
   |----------------------|
   |                      |
   v                      v
Home Page              Contact Page
   |
   |-- Hero
   |-- Services
   |-- Process
   |-- Why Us
   |-- FAQ
   |-- CTA
   |-- Footer
   |
   v
Reusable Components
   |
   |-- Navbar
   |-- Contact Actions
   |-- Service Cards
   |-- FAQ Items
   |-- Process Steps
   |
   v
External Communication
   |
   |-- WhatsApp
   |-- Phone
   |-- Email
```

The application currently operates entirely on the frontend. It does not use a custom backend API or database.

---

## Project Structure

```text
DeedBanwao/
│
├── public/
│   ├── _redirects
│   ├── blueprint-grid.png
│   ├── db-favicon.png
│   ├── db-favicon.svg
│   ├── db-logo.png
│   ├── deedbanwao-brand.png
│   ├── favicon.png
│   ├── favicon.svg
│   ├── robots.txt
│   └── sitemap.xml
│
├── src/
│   │
│   ├── assets/
│   │   └── images/
│   │       ├── bg_image.png
│   │       ├── bg_image_2.jpg
│   │       ├── deedbanwao-brand.png
│   │       ├── deedbanwao_logo.svg
│   │       ├── hero-background.jpg
│   │       ├── hero_image.png
│   │       ├── property-document.png
│   │       └── site_logo.png
│   │
│   ├── Pages/
│   │   │
│   │   ├── Home/
│   │   │   └── Home.jsx
│   │   │
│   │   └── Contact/
│   │       ├── Contact.jsx
│   │       ├── ContactMethod.jsx
│   │       └── contact.data.js
│   │
│   ├── components/
│   │   │
│   │   ├── CTA/
│   │   │   └── CTA.jsx
│   │   │
│   │   ├── FAQ/
│   │   │   ├── FAQ.jsx
│   │   │   ├── FAQItem.jsx
│   │   │   └── faq.data.js
│   │   │
│   │   ├── FloatingContactActions/
│   │   │   └── FloatingContactActions.jsx
│   │   │
│   │   ├── Footer/
│   │   │   ├── Footer.jsx
│   │   │   └── footer.data.js
│   │   │
│   │   ├── Hero/
│   │   │   ├── Hero.jsx
│   │   │   ├── HeroBackground.jsx
│   │   │   └── HeroContent.jsx
│   │   │
│   │   ├── Navbar/
│   │   │   ├── Navbar.jsx
│   │   │   ├── NavLinks.jsx
│   │   │   ├── ContactActions.jsx
│   │   │   └── contact.data.js
│   │   │
│   │   ├── Process/
│   │   │   ├── Process.jsx
│   │   │   ├── ProcessStep.jsx
│   │   │   └── process.data.js
│   │   │
│   │   ├── Services/
│   │   │   ├── Services.jsx
│   │   │   ├── ServiceCard.jsx
│   │   │   └── services.data.js
│   │   │
│   │   └── WhyUs/
│   │       ├── WhyUs.jsx
│   │       ├── WhyUsItem.jsx
│   │       └── whyUs.data.js
│   │
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
│
├── .gitignore
├── eslint.config.js
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
├── vercel.json
└── README.md
```

### Important Directories

**`src/Pages/`**

Contains route-level pages:

- `Home/` — Main landing page.
- `Contact/` — Dedicated contact page.

**`src/components/`**

Contains reusable UI components and their supporting data.

**`src/assets/images/`**

Contains brand assets, illustrations and other image resources used by the application.

**`public/`**

Contains static assets, favicon files, search-engine configuration and other publicly accessible resources.

---

## Routing

React Router DOM is used for client-side navigation.

| Route | Component | Description |
|---|---|---|
| `/` | Home | Main website and all service sections |
| `/contact` | Contact | Business contact information and communication options |

The main application is initialized through `src/main.jsx` and configured in `src/App.jsx`.

`App.jsx` also manages:

- BrowserRouter.
- Global navigation.
- Floating contact actions.
- Route rendering.
- Route-aware page metadata.
- GSAP page transitions.

---

## Styling System

The project uses Tailwind CSS 4 through its Vite integration.

### Brand Colors

| Color | Hex Code | Usage |
|---|---|---|
| Primary Blue | `#193A7E` | Primary branding, headings and buttons |
| Accent Green | `#16A66A` | Highlighted text and WhatsApp actions |
| Light Blue | `#EFF6FC` | Hero background |
| Pale Blue | `#EAF2F9` | Secondary sections |
| Light Background | `#F3F7FB` | General page backgrounds |
| White | `#FFFFFF` | Cards and navigation surfaces |

### Typography

The application imports two Google Fonts:

- **Inter Tight** — Main headings.
- **Noto Sans** — Body text, labels, buttons and supporting content.

Global font configuration is maintained in `src/index.css`.

---

## Communication Integrations

The website currently uses direct communication handoffs instead of a custom backend.

### WhatsApp

The website uses WhatsApp deep links:

```text
https://wa.me/<phone-number>
```

The homepage enquiry form generates a pre-filled WhatsApp message containing the visitor's information.

### Phone

Direct phone functionality uses:

```text
tel:<phone-number>
```

### Email

Email communication uses:

```text
mailto:<email-address>
```

The associate advocate form prepares an email containing the submitted information.

These integrations allow visitors to contact DeedBanwao without creating an account on the website.

---

## SEO Configuration

SEO-related configuration is primarily maintained in `index.html`, with route-specific metadata updates handled in `src/App.jsx`.

### Implemented Metadata

- Title and description.
- Keywords.
- Author and publisher.
- Robots directives.
- Canonical URL.
- Geographic metadata.
- Open Graph metadata.
- Twitter/X metadata.
- Theme color.
- Favicon.
- Apple touch icon.

### Structured Data

Three JSON-LD structured data blocks are configured:

1. Organization
2. LocalBusiness
3. WebSite

### Sitemap

The sitemap is located at:

```text
public/sitemap.xml
```

Currently included routes:

- `https://deedbanwao.com/`
- `https://deedbanwao.com/contact`

### Robots Configuration

The robots file is located at:

```text
public/robots.txt
```

It allows search-engine crawlers to access the website and references the sitemap.

---

## Getting Started

### Prerequisites

Make sure you have installed:

- Node.js compatible with the installed Vite version.
- npm.
- Git.

### 1. Clone the Repository

```bash
git clone https://github.com/yugrastogi/DeedBanwao.git
```

### 2. Navigate to the Project

```bash
cd DeedBanwao
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Start the Development Server

```bash
npm run dev
```

Vite will start the local development server.

Open:

```text
http://localhost:5173
```

---

## Available Scripts

The following scripts are defined in `package.json`.

| Command | Description |
|---|---|
| `npm run dev` | Starts the development server |
| `npm run build` | Generates the production build |
| `npm run preview` | Previews the production build |
| `npm run lint` | Runs ESLint |

### Production Build

```bash
npm run build
```

The generated production files are placed in:

```text
dist/
```

To preview the production build locally:

```bash
npm run preview
```

---

## Environment Variables

The current application does not require a custom `.env` configuration.

There is no custom backend API, database connection or authentication service in the current repository.

---

## Deployment

The project is configured around a Vite production build.

The production build is generated using:

```bash
npm run build
```

Build output:

```text
dist/
```

Production domain:

https://deedbanwao.com

The repository also contains:

- `vercel.json`
- `public/_redirects`

These are deployment-related configuration files. The actual hosting configuration should be checked in the deployment dashboard before changing routing or rewrite settings.

---

## Current Implementation Scope

| Feature | Current Status |
|---|---|
| Homepage | Implemented |
| Contact page | Implemented |
| Service listing | Implemented — 24 services |
| Service categories | Implemented |
| Service enquiry navigation | Implemented |
| Quick enquiry form | WhatsApp handoff |
| Documentation process | Implemented |
| Why DeedBanwao section | Implemented |
| FAQ accordion | Implemented |
| CTA section | Implemented |
| Responsive navbar | Implemented |
| Mobile menu animations | Implemented |
| Floating contact actions | Implemented |
| Associate advocate form | Email handoff |
| GSAP animations | Implemented |
| Route-aware metadata | Implemented |
| Structured data | Implemented |
| Sitemap | Present |
| Robots configuration | Present |
| Backend API | Not included |
| Database | Not included |
| User authentication | Not included |
| Admin dashboard | Not included |
| Persistent enquiry storage | Not included |
| Online payments | Not included |

---

## Future Development

Potential areas for expanding the platform include:

### Backend and Enquiry Management

- Introduce a backend API.
- Add persistent customer enquiry storage.
- Build an admin dashboard.
- Track enquiry status and follow-ups.
- Add automated enquiry notifications.

### Customer Experience

- Appointment scheduling.
- Customer enquiry tracking.
- More detailed service-specific pages.
- Additional documentation guides.
- Improved enquiry workflows.

### SEO and Performance

- Expand location-specific landing pages.
- Improve structured data coverage.
- Monitor search performance.
- Optimize image delivery.
- Improve accessibility and loading performance.

These are potential enhancements and are not currently implemented features.

---

## Contact

**DeedBanwao**

Property Registration, Deed Drafting & Documentation Assistance.

**Address:**  
48 Godwin Estate, Roorkee Road, Meerut, Uttar Pradesh – 250001, India.

**Phone:**  
+91 7983320163

**WhatsApp:**  
+91 7983320163

**Email:**  
deedbanwao@gmail.com

**Website:**  
https://deedbanwao.com

---

<p align="center">
  <strong>Paper Sahi Toh Property Sahi.</strong>
  <br />
  DeedBanwao — Making Property Documentation Simpler.
</p>
