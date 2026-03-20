Hexora Labs LLC — Website Handoff

Overview

Single-file premium agency website for Hexora Labs LLC.

Built with vanilla HTML, CSS, and JavaScript. No frameworks. No dependencies. No build step required.![ref1]

File Structure

hexora-labs.html        ← The entire website (single file) README.md               ← This file![ref1]

Tech Stack![](Aspose.Words.41b1ba16-c407-4e13-b258-69d0ec096826.002.png)



|Layer|Technology|
| - | - |
|Markup|HTML5|
|Styling|CSS3 (custom properties, grid, flex)|
|Scripts|Vanilla JavaScript (ES5-safe IIFE)|
|Fonts|Google Fonts (Sora, DM Sans, DM Mono) — loaded via CDN|
|Icons|Inline SVG|
|Backend|None (static file)|

Pages

The site uses a client-side page system (no routing library).

All 6 pages live inside the single HTML file and are toggled via CSS  display .

![](Aspose.Words.41b1ba16-c407-4e13-b258-69d0ec096826.003.png)![](Aspose.Words.41b1ba16-c407-4e13-b258-69d0ec096826.004.png)![](Aspose.Words.41b1ba16-c407-4e13-b258-69d0ec096826.005.png)



||||
| :- | :- | :- |
|Page ID|Route Key|Status|
|home-page|home|Live|
|services-page|services|Live|
|about-page|about|Live|
|contact-page|contact|Live|
|rnd-page|rnd|Coming Soon|
|learn-page|learn|Coming Soon|

Navigation Function

All internal links use:

nav\_go('page-key');

Example:

<a onclick="nav\_go('contact')">Get a Quote</a>

Important: Do NOT use  href="#" on any internal link. This causes iOS Safari to show an “Open Link” dialog. All internal navigation must go through ![](Aspose.Words.41b1ba16-c407-4e13-b258-69d0ec096826.006.png) nav\_go() only.![](Aspose.Words.41b1ba16-c407-4e13-b258-69d0ec096826.007.png)

Contact Details

These are hardcoded throughout the site. If they change, do a global find & replace.



|Field|Value|
| - | - |
|Name|Sana John Evangelist|
|Role|Customer Relationship & Consultant|
|Phone|+91 9949 591 364|
|Email|sanajohnevangelist@gmail.com|
|WhatsApp|https://wa.me/919949591364|
|||
|||
Address 214 Maplewood Drive, Suite 102, Hagerstown, MD 21740![](Aspose.Words.41b1ba16-c407-4e13-b258-69d0ec096826.008.png)![](Aspose.Words.41b1ba16-c407-4e13-b258-69d0ec096826.009.png)

Design Tokens

All design variables are defined at the top of the  <style> block:

:root {

`  `--black:      #0a0a0a;

`  `--off-white:  #f5f4f0;

`  `--white:      #ffffff;

`  `--muted:      #666666;

`  `--accent:     #c8f53e;   /\* lime — use sparingly \*/

`  `--font-display: 'Sora', sans-serif;

`  `--font-body:    'DM Sans', sans-serif;   --font-mono:    'DM Mono', monospace;

`  `--radius:    4px;   --radius-lg: 12px; }

To rebrand colors or fonts, only edit these variables. Everything else inherits from them.![ref2]

Responsive Breakpoints![](Aspose.Words.41b1ba16-c407-4e13-b258-69d0ec096826.011.png)



|Breakpoint|Behavior|
| - | - |
|≤ 1100px|Nav padding reduced, link gap tightened|
|≤ 1024px|Grids collapse to single column|
|≤ 900px|Desktop nav hidden, hamburger menu shown|
|≤ 768px|All multi-column layouts stack vertically|
|≤ 480px|CTAs go full-width, typography scales down|

Key Components

Navbar

- Fixed position,  z-index: 9000
- Becomes frosted glass on scroll ( .scrolled class toggled via JS)
- Hamburger opens a fullscreen overlay menu on mobile
- Body scroll is locked when mobile menu is open

Custom Cursor

- Desktop only — auto-disabled on touch devices via

window.matchMedia('(pointer:coarse)')

- Two elements:  #cursorDot and  #cursorRing
- Enlarges on hover over interactive elements

Scroll Reveal

- Elements with class  .reveal animate in when they enter the viewport
- Uses  IntersectionObserver
- Stagger delays:  .reveal-delay-1 through  .reveal-delay-4

Counter Animation

- Targets  .stat-number and  .trust-big
- Counts up from 0 when element enters viewport
- Snaps to exact original value on completion

Contact Form

- Native HTML5 form with JS validation
- Validates: first name, last name, email format, message
- Shows inline field-level error messages
- Loading spinner state → success state on submit
- Currently frontend-only — see Backend Integration section below![](Aspose.Words.41b1ba16-c407-4e13-b258-69d0ec096826.012.png)

Backend Integration (Form)

The contact form is currently frontend-only with a simulated delay.

To wire it to a real backend, replace the  setTimeout block in the form submit handler:

// FIND THIS (around line ~970 in the script block): setTimeout(function(){

`  `btn.innerHTML = '✓ Message sent...';

`  `// ...

}, 1400);

// REPLACE WITH a real fetch call, for example Formspree: fetch('https://formspree.io/f/YOUR\_FORM\_ID', {

`  `method: 'POST',

`  `headers: { 'Content-Type': 'application/json' },

`  `body: JSON.stringify({

`    `name: fn.value + ' ' + ln.value,

`    `email: em.value,

`    `company: document.getElementById('co').value,

`    `message: msg.value

`  `})

})

.then(function(res){

`  `if(res.ok){

`    `btn.innerHTML = '✓ Message sent. We\'ll reply within 24 hours.';     btn.style.background = 'var(--accent)';

`    `btn.style.color = 'var(--black)';

`    `form.reset();

`  `}

})

.catch(function(){

`  `btn.innerHTML = 'Something went wrong. Please email us directly.';   btn.disabled = false;

});

Recommended form backends (no server required)

- Formspree — free tier available
- Netlify Forms — free if hosting on Netlify
- Web3Forms — free, no account needed![ref3]

Deployment

The site is a single static HTML file. It can be deployed anywhere.

Netlify Drop (fastest — 30 seconds)

1. Go to netlify.com/drop
1. Drag and drop  hexora-labs.html
1. Rename it to  index.html if prompted
1. Done — live URL instantly

Netlify / Vercel via Git

1. Create a repo and add  hexora-labs.html renamed to 
1. Connect repo to Netlify or Vercel
1. No build command needed
1. Publish directory:  / (root)

index.html

GitHub Pages

1. Push  index.html to a repo
1. Settings → Pages → Source:  main branch,  / (root)
1. Live in ~60 seconds

Custom Domain

After deployment, add your domain in the platform’s DNS settings. No special config needed — it’s a static file.![ref3]

Things NOT To Do

- Do not add  href="#" to any internal navigation link — causes iOS popup
- Do not remove the  nav\_go() function — all internal routing depends on it
- Do not rename page div IDs (e.g.  home-page ,  contact-page ) without updating the pages object in the script
- Do not add a  <base> tag — it will break the page system
- Do not use  localStorage or  sessionStorage — not needed and may conflict with hosting environments![](Aspose.Words.41b1ba16-c407-4e13-b258-69d0ec096826.014.png)

Browser Support![](Aspose.Words.41b1ba16-c407-4e13-b258-69d0ec096826.015.png)



|Browser|Support|
| - | - |
|Chrome 90+|![ref4] Full|
|Safari 14+|![ref4] Full|
|Firefox 88+|![ref4] Full|
|Edge 90+|![ref4] Full|
|iOS Safari 14+|![ref4] Full|
|Android Chrome|![ref4] Full|
|IE 11|![](Aspose.Words.41b1ba16-c407-4e13-b258-69d0ec096826.017.png) Not supported|

Content Updates



|What to change|Where to find it|
| - | - |
|Company name|<title> , nav logo, footer logo|
|Hero headline|<p>.hero-headline inside </p><p>#home</p>|
|Services content|.services-grid in  #services-preview|
|Testimonials|.testimonials-grid in  #testimonials|
|Case studies|.work-grid in  #work|
|Certifications|.cert-groups in  #certifications|
|Contact details|Global find & replace (see Contact Details table)|
|Footer address|.footer-address in  <footer>|
|Trust stats (275+, 8+)|.stat-number in hero,  .trust-big in trust section|
|||
|||
|||
|Accent color|--accent in  :root|

Questions![ref2]

Contact the build team or refer to inline code for any component-specific logic.

All JavaScript is contained in a single  <script> block at the bottom of the file, wrapped in an IIFE for scope safety.

[ref1]: Aspose.Words.41b1ba16-c407-4e13-b258-69d0ec096826.001.png
[ref2]: Aspose.Words.41b1ba16-c407-4e13-b258-69d0ec096826.010.png
[ref3]: Aspose.Words.41b1ba16-c407-4e13-b258-69d0ec096826.013.png
[ref4]: Aspose.Words.41b1ba16-c407-4e13-b258-69d0ec096826.016.png
