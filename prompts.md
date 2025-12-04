# TechFlow Website - Exact Prompts to Recreate This Page

Use these prompts in sequence to recreate the exact TechFlow landing page.

---

## MASTER SYSTEM PROMPT (Use First)

```
You are an expert Frontend Developer. Create a modern, responsive landing page using:

**Tech Stack:**
- HTML5 with semantic elements
- Tailwind CSS via CDN: <script src="https://cdn.tailwindcss.com"></script>
- FontAwesome 6.4: <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
- Google Fonts Inter: <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">

**Design System:**
- Primary color: Indigo (indigo-600)
- Text: slate-900 (headings), slate-600 (body)
- Font: Inter
- Buttons: rounded-xl with shadow-lg shadow-indigo-200
- Cards: rounded-2xl with border border-gray-100
- Section padding: py-20 md:py-28
- Container: max-w-7xl mx-auto px-4 sm:px-6 lg:px-8

Provide clean, production-ready HTML code only.
```

---

## PROMPT 1: NAVIGATION BAR

```
Create a fixed navigation bar with:

1. Structure: fixed top-0 w-full z-50, white background with backdrop blur, border-b border-gray-100
2. Height: h-16 with max-w-7xl container

3. Logo (left): 
   - 8x8 indigo-600 rounded-lg box with white bolt icon (fa-bolt)
   - "TechFlow" text in text-xl font-bold text-slate-900

4. Desktop menu (center): Hidden on mobile (hidden md:flex)
   - Links: Home, Features, Pricing, Testimonials, FAQ, Contact
   - Style: text-slate-600 hover:text-indigo-600 hover:bg-indigo-50 px-4 py-2 rounded-lg

5. Right side (desktop):
   - Dark mode toggle button with moon icon (fa-moon)
   - "Sign In" text link
   - "Get Started Free" button: bg-indigo-600 text-white px-5 py-2.5 rounded-lg

6. Mobile: Hamburger button (fa-bars) that toggles a dropdown menu with all links

Include JavaScript to toggle mobile menu and change hamburger to X icon.
```

---

## PROMPT 2: HERO SECTION

```
Create a hero section with:

1. Layout: Two columns on desktop (lg:flex-row), stacked on mobile
   - Background: bg-gradient-to-br from-gray-50 via-white to-indigo-50
   - Padding: pt-24 pb-16 md:pt-32 md:pb-24

2. Left column (text):
   - Badge: "New: AI-Powered Insights Available" with sparkle icon, bg-indigo-100 text-indigo-700 rounded-full
   - H1: "Scale Your Business with Intelligent Tools"
     - "Intelligent Tools" should have gradient text (from-indigo-600 to-purple-600)
   - Paragraph: "Streamline operations, boost productivity, and drive growth..."
   - Two CTA buttons:
     - Primary: "Start Free Trial" bg-indigo-600 with arrow icon
     - Secondary: "Watch Demo" white with play icon
   - Trust indicators:
     - 4 overlapping avatar images (use Unsplash URLs)
     - "2,000+ companies trust TechFlow"
     - 5 amber stars with "4.9/5"

3. Right column (image):
   - Main dashboard image from Unsplash
   - Two floating cards with animations:
     - Bottom-left: "+127% Revenue Growth" with chart icon
     - Top-right: "50K+ Active Users" with users icon

Use these image URLs:
- Main: https://images.unsplash.com/photo-1551434678-e076c223a692?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80
- Avatars: https://images.unsplash.com/photo-1534528741775-53994a69daeb?auto=format&fit=crop&w=100&h=100
```

---

## PROMPT 3: TRUSTED BY LOGOS SECTION

```
Create a "Trusted by industry leaders" section:

1. White background with border-y border-gray-100
2. Padding: py-12
3. Centered heading: "Trusted by industry leaders" in text-sm text-slate-500 uppercase tracking-wider
4. Flex row of company logos using FontAwesome brand icons:
   - Google (fa-google)
   - Microsoft (fa-microsoft)
   - Amazon (fa-amazon)
   - Spotify (fa-spotify)
   - Slack (fa-slack)
5. Logos should be grayscale with opacity-60, hover to full color
```

---

## PROMPT 4: ANIMATED STATS SECTION

```
Create a statistics section with:

1. Background: gradient from-indigo-600 via-purple-600 to-indigo-600 with animated gradient shift
2. Grid: 4 columns on desktop, 2 on mobile
3. White text, centered

4. Stats with counters (animate numbers on scroll):
   - 10,000+ Active Users
   - 500+ Companies
   - 99% Uptime
   - 24/7 Support

Use data-target attributes and JavaScript IntersectionObserver to animate counters when visible.
```

---

## PROMPT 5: FEATURES SECTION

```
Create a features section with 6 cards:

1. Section header:
   - "Features" badge in indigo pill
   - "Everything you need to succeed" heading
   - Description paragraph

2. Grid: 3 columns on desktop, responsive
3. Each card has:
   - Icon in 14x14 gradient rounded-xl box (unique color per card)
   - Title (text-xl font-bold)
   - Description
   - "Learn more" link with arrow

4. Features:
   - Real-time Analytics (fa-chart-line, indigo gradient)
   - Secure Cloud Storage (fa-shield-halved, emerald gradient)
   - Team Collaboration (fa-users, violet gradient)
   - Workflow Automation (fa-bolt, amber-orange gradient)
   - Easy Integrations (fa-plug, rose-pink gradient)
   - 24/7 Support (fa-headset, cyan-teal gradient)

5. Hover effects: scale icon, lift card (-translate-y-2), increase shadow
```

---

## PROMPT 6: PRICING SECTION

```
Create a pricing section with 3 tiers:

1. Background: bg-gradient-to-br from-gray-50 to-indigo-50
2. Header with monthly/yearly toggle switch
3. Three pricing cards:

Starter ($9/mo, $7 yearly):
- 5 projects, 5GB storage, basic analytics, email support
- Outline button style

Professional ($29/mo, $23 yearly) - FEATURED:
- Gradient background (indigo to purple)
- "Most Popular" badge
- Unlimited projects, 100GB, advanced analytics, priority support, team collaboration
- White button

Enterprise ($99/mo, $79 yearly):
- Everything in Pro, unlimited storage, custom integrations, dedicated support, SLA
- Outline button, "Contact Sales"

Include JavaScript for billing toggle that switches between monthly/yearly prices.
```

---

## PROMPT 7: TESTIMONIALS SECTION

```
Create a testimonials carousel with 3 cards:

1. White background, section padding
2. Header: "Testimonials" badge, "Loved by thousands of users" heading

3. Three testimonial cards side by side:
   - 5 amber stars
   - Quote text
   - Author photo (Unsplash), name, title

4. Testimonials:
   - Sarah Johnson, CEO TechStart Inc - about automation
   - Michael Chen, Product Manager InnovateCo - about analytics
   - Emily Rodriguez, Operations Lead GrowthLabs - about support

5. Navigation: prev/next buttons (circular, border style)

Use Unsplash photos for testimonial authors.
```

---

## PROMPT 8: FAQ SECTION

```
Create an FAQ accordion section:

1. Background: gradient from-gray-50 to-indigo-50
2. Header: "FAQ" badge, "Frequently asked questions" heading
3. Max-width: max-w-4xl for readability

4. 5 FAQ items as accordion:
   - How does the 14-day free trial work?
   - Can I change my plan later?
   - What integrations do you support?
   - Is my data secure?
   - Do you offer refunds?

5. Each item:
   - White background, rounded-xl
   - Question with chevron icon
   - Answer hidden by default, expands on click
   - Only one item open at a time

Include JavaScript for accordion functionality.
```

---

## PROMPT 9: CONTACT SECTION

```
Create a two-column contact section:

1. White background
2. Header: "Contact Us" badge, "Let's start a conversation" heading

3. Main container: rounded-3xl shadow-xl, two columns

4. Left column (indigo gradient background, white text):
   - "Get in touch" heading
   - Description
   - Contact info with icons in semi-transparent boxes:
     - Email: contact@techflow.com
     - Phone: +1 (555) 123-4567
     - Address: 123 Innovation Drive, Tech Valley, CA 94043
   - Social icons: Twitter, LinkedIn, Instagram, GitHub

5. Right column (white, form):
   - First name, Last name (side by side)
   - Email
   - Subject (dropdown)
   - Message (textarea)
   - Privacy checkbox
   - Submit button with paper-plane icon

All inputs: rounded-xl, bg-gray-50, focus:bg-white
Include form submission JavaScript that shows success message.
```

---

## PROMPT 10: FOOTER

```
Create a comprehensive footer:

1. Background: bg-slate-900, white/gray text
2. Padding: py-16

3. 5-column grid:
   - Brand column (spans 2): logo, description, newsletter signup
   - Product: Features, Pricing, Integrations, Changelog, API Docs
   - Company: About Us, Careers, Blog, Press, Contact
   - Resources: Help Center, Community, Tutorials, Status, Partners

4. Bottom bar with border-t:
   - Copyright: © 2025 TechFlow
   - Legal links: Privacy Policy, Terms of Service, Cookie Policy
   - Social icons: Twitter, GitHub, LinkedIn, Discord, YouTube

Newsletter: email input (slate-800 bg) + Subscribe button (indigo-600)
```

---

## PROMPT 11: INTERACTIVE FEATURES

```
Add these JavaScript features to the complete page:

1. Back to Top Button:
   - Fixed position bottom-right
   - Appears after scrolling 500px
   - Smooth scroll to top on click
   - Gradient background with shadow

2. Dark Mode Toggle:
   - Saves preference to localStorage
   - Toggles 'dark' class on html element
   - Changes moon icon to sun icon

3. Scroll Animations:
   - Use IntersectionObserver (performant)
   - Elements with .scroll-animate class fade in when visible
   - Animate once, then unobserve

4. Cookie Consent Banner:
   - Fixed at bottom
   - Shows after 2 seconds if not previously accepted
   - Accept/Decline buttons save to localStorage

All JavaScript should be optimized with:
- Passive event listeners for scroll
- Throttled scroll handlers
- IntersectionObserver instead of scroll calculations
```

---

## COMPLETE PAGE PROMPT

```
Create a complete TechFlow landing page combining all sections in order:
1. Navigation (fixed)
2. Hero with floating cards
3. Trusted by logos
4. Animated stats counter
5. Features (6 cards)
6. Pricing (3 tiers with toggle)
7. Testimonials (carousel)
8. FAQ (accordion)
9. Contact (form + info)
10. Footer

Include:
- All CDN links (Tailwind, FontAwesome, Inter font)
- Smooth scroll behavior
- Back to top button
- Dark mode toggle
- Scroll animations using IntersectionObserver
- Cookie consent banner
- All interactive JavaScript at end of body

Design: Indigo primary color, Inter font, modern rounded components
Fully responsive with mobile menu
All images from Unsplash with proper URLs
```

---

## NOTES FOR BEST RESULTS

1. **Use the Master System Prompt first** to set context
2. **Generate sections individually** for better control
3. **Test on mobile** immediately after generation
4. **Avoid performance-heavy features** like:
   - Cursor follow effects
   - Loading screens
   - Too many simultaneous animations
5. **Use IntersectionObserver** instead of scroll event listeners
6. **Add passive: true** to scroll listeners for better performance
