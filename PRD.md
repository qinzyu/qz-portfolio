# Updated PRD Sections: Qinzi Yu UX/Product Design Portfolio

## 1. Updated Product Positioning

The portfolio should position Qinzi Yu as a **Product Designer in tech** with strong UX research, UI design, product thinking, and end-to-end design process experience.

The tone should feel polished, strategic, modern, and product-led. It should avoid looking like a student portfolio or a purely academic UX case study website.

### Updated Positioning Statement

Qinzi Yu is a Toronto-based Product Designer who creates research-led, visually refined, and interaction-focused digital experiences.

### Updated Homepage Hero Copy

Hi, I’m Qinzi — a Product Designer based in Toronto.
I design thoughtful digital products through user research, clear systems thinking, and polished interface design.

### Alternative Hero Copy

Product Designer focused on research-led UX, refined UI systems, and meaningful digital interactions.

## 2. Updated Build Strategy

The portfolio should use a **dual design-and-code workflow**:

1. Design the full portfolio experience in Figma first.
2. Build the production website using code.
3. Deploy the final site on Cloudflare Pages with HTTPS.

### Recommended Workflow

#### Phase 1: Figma Design

Create high-fidelity desktop and mobile designs for:

* Homepage
* Work/project index
* T-Parker case study
* UofT Folio case study
* About page
* Resume placeholder section
* Contact section

Use Figma to define:

* Layout system
* Typography scale
* Color palette
* Project-card interactions
* Case-study templates
* Motion direction
* Responsive behavior

#### Phase 2: Development

Build the site using:

* Next.js or Astro
* Tailwind CSS
* Framer Motion or GSAP for selective animations
* MDX or structured content files for case studies
* Cloudflare Pages for deployment

### Recommended Technical Stack

Primary recommendation:

* Framework: Astro or Next.js
* Styling: Tailwind CSS
* Animation: Framer Motion, GSAP, or native CSS transitions
* Hosting: Cloudflare Pages
* Domain: Free Cloudflare Pages subdomain
* HTTPS: Enabled through Cloudflare
* Repository: GitHub
* Analytics: Cloudflare Web Analytics or Google Analytics 4

### Framework Recommendation

If the goal is a highly polished design portfolio with mostly static pages, **Astro + Tailwind + Cloudflare Pages** is the best option.

If the goal is to practice modern React and build a more scalable product-style portfolio, **Next.js + Tailwind + Cloudflare Pages** is also strong.

Final recommendation:

Use **Astro** if performance and simplicity matter most.
Use **Next.js** if Qinzi wants to practice React and later expand the site with more interactive product features.

## 3. Updated Hosting Requirement

The portfolio should be deployed through **Cloudflare Pages** using a free subdomain with HTTPS enabled.

### MVP Deployment Requirements

* Host on Cloudflare Pages
* Use a free Cloudflare Pages subdomain
* Connect the site to GitHub
* Automatically deploy when changes are pushed to the main branch
* Enable HTTPS
* Add basic analytics
* Ensure the site is mobile responsive
* Confirm all project links, resume placeholder, and contact links work

### Suggested Free Subdomain Options

* `qinzi-portfolio.pages.dev`
* `qinziyu.pages.dev`
* `qinzi-design.pages.dev`
* `qinzi-product-design.pages.dev`

A paid custom domain can be added later, but it is not required for MVP.

## 4. Updated UofT Folio Case Study Requirements

### Case Study Goal

Present UofT Folio as a substantial product design project where Qinzi contributed across the full UX/UI process.

Since there is no live link available right now, the case study should focus on process, role, design decisions, research contribution, stakeholder collaboration, and final design artifacts.

### Suggested Case Study Title

UofT Folio: Designing a Digital Platform Experience for University of Toronto

### Suggested Subtitle

An end-to-end UX/UI project focused on improving how users interact with a university digital platform through research, client collaboration, information architecture, and interface design.

### Updated Role Description

Qinzi contributed across the full UX/UI design process, including product design, questionnaire development, client meetings, research synthesis, interface design, and key design decisions.

### Suggested “My Role” Section

As part of the UofT Folio project, I contributed across the full product design process. My responsibilities included developing research questionnaires, participating in client meetings, identifying user needs, supporting UX strategy, designing interface solutions, and contributing to key design decisions throughout the project.

This project strengthened my ability to work with stakeholders, translate research into product direction, and design digital experiences within real institutional constraints.

### Required Folio Case Study Structure

1. Overview

   * What Folio is
   * Who the platform serves
   * Project context
   * Team and timeline

2. My Role

   * Product design
   * Questionnaire development
   * Client meetings
   * UX research
   * UI design
   * Design decision-making

3. Challenge

   * What user or institutional problem the platform needed to solve
   * What constraints existed
   * What made the design problem complex

4. Discovery

   * Stakeholder conversations
   * Client meetings
   * Research questions
   * Questionnaire design
   * User needs

5. Synthesis

   * Key findings
   * User pain points
   * Opportunity areas
   * Design implications

6. Information Architecture

   * Site structure
   * Navigation decisions
   * Content organization
   * User flow improvements

7. UX/UI Design

   * Wireframes
   * Page layouts
   * Interaction decisions
   * Visual design system
   * Accessibility considerations

8. Key Design Decisions
   Each decision should explain:

   * What problem was identified
   * What design option was chosen
   * Why that choice supported user needs
   * How it improved the experience

9. Final Experience

   * Final screens
   * Main user flows
   * UI highlights
   * Responsive design examples

10. Reflection

* What Qinzi learned from client collaboration
* How the project improved her product design thinking
* What she would improve in a future version

### Placeholder Note

Until screenshots or a live link are available, the page should include clearly labeled placeholders:

* Final UI screenshots — coming soon
* Research artifact preview — coming soon
* Information architecture diagram — coming soon
* Client/stakeholder process summary — to be added

These placeholders should look intentional and polished, not unfinished.

## 5. Updated Resume Requirement

The website should include a resume placeholder for MVP.

### Resume Section Behavior

In the header:

* Label: Resume
* Link can go to `/resume`

On the resume page:

* Show a polished placeholder state

Suggested placeholder copy:

Resume coming soon.
In the meantime, please contact me directly for my latest experience and project background.

CTA:

* Email Qinzi
* Connect on LinkedIn

Once the final resume PDF is ready, replace the placeholder with:

* Download Resume button
* Embedded PDF preview, optional
* Last updated date

## 6. Updated Content Scope

The portfolio should stay strictly focused on design and product work.

### Include

* UX case studies
* Product design process
* UI design work
* Research artifacts
* Design systems
* Prototypes
* Product thinking
* Visual and interaction design

### Exclude

* IELTS content
* Immigration content
* General career transition content
* Personal blog content for MVP
* Banking-only positioning unless directly relevant to a project

## 7. Updated Project Priority

### MVP Project Order

1. T-Parker
   Primary case study. Strongest current project because it has a clear UX process, research methods, testing, and product concept.

2. UofT Folio
   Secondary major case study. Should emphasize full-process contribution, client collaboration, product design, and UX/UI decisions.

3. Future Project Placeholder
   Optional placeholder for one future coded or product-design project.

## 8. Updated Portfolio Style Direction

The visual direction should feel like a top-tier product designer portfolio, not a template website.

### Desired Style

* Editorial
* Minimal but memorable
* Product-focused
* Motion-rich but controlled
* High-contrast typography
* Strong case-study storytelling
* Premium visual rhythm
* Elegant transitions
* Clear design-process hierarchy

### Motion Principles

Animations should be used to guide attention and reinforce the story.

Use:

* Smooth hero text reveal
* Subtle project-card hover states
* Scroll-triggered case-study section reveals
* Sticky case-study progress navigation
* Before/after prototype comparisons
* Interactive process timelines
* Hover annotations on design decisions

Avoid:

* Random decorative effects
* Excessive parallax
* Slow loading animations
* Motion that makes the site feel like an agency landing page instead of a designer portfolio
* Animations that distract from case-study reading

## 9. Updated MVP Definition

The MVP is successful when:

1. The site is live on a free Cloudflare Pages domain.
2. HTTPS is enabled.
3. Homepage is polished and responsive.
4. T-Parker case study is fully written and visually designed.
5. UofT Folio case study has a complete written structure and polished placeholders where screenshots are missing.
6. Resume section has a professional placeholder.
7. Contact links work.
8. The visual style feels competitive with strong modern product design portfolios.
9. The site clearly positions Qinzi as a Product Designer in tech.
10. The site can be updated easily as more project assets become available.

## 10. Revised Open Questions

Only a few details remain needed later:

1. What was the exact timeline for the UofT Folio project?
2. Who were the target users for Folio?
3. What were the main client goals or constraints?
4. Are there any screenshots, Figma files, diagrams, or documents that can be added later?
5. What email and LinkedIn URL should be used in the final contact section?
