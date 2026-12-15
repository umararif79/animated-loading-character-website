WebScout — Animated Website Guide Template
A responsive, single-file website template featuring Scout, a friendly animated character who reacts to visitors, shares contextual hints, and performs a playful “search” animation before showing an internal page.

Features
Animated mascot: Scout tracks the visitor’s pointer with its eyes, blinks, bobs, thinks, and reacts to clicks.
Search-before-navigation effect: When a visitor selects an internal link, Scout scans the destination, announces what it found, and then reveals the page.
Eight sample views: Home, Features, Playground, Pricing, About, Field Journal, Featured Article, and Contact.
Interactive Playground: Try page links, reaction buttons, and the live search log.
Visitor feedback: Contextual speech bubbles, status badge, and toast messages.
Responsive layout: Adapts to desktop and mobile screens.
Reduced-motion support: Respects the visitor’s prefers-reduced-motion setting.
No dependencies or build step: HTML, CSS, JavaScript, and SVG are all included in 
index.html
.
Getting started
No installation or package manager is required. Clone or download the repository, then open 
index.html
 in a browser.

To run it from a local web server instead:

Bash

python3 -m http.server 8000
Then open http://localhost:8000.

Sample routes
The template uses hash-based navigation, so each view can be opened directly:

View	URL fragment
Home	#home
Features	#features
Playground	#demo
Pricing	#pricing
About	#about
Field Journal	#blog
Featured Article	#article
Contact	#contact
How the navigation demo works
All sample pages are already included in the HTML document. When a visitor clicks a link marked with data-nav, the JavaScript reads the destination’s entry in PAGE_INFO, plays Scout’s search animation, and then switches to the matching element marked with data-page. Browser back and forward navigation are also supported.

The search is a front-end demonstration. It searches the template’s predefined sample descriptions; it does not crawl or fetch external websites. The Contact form validates the name and message and displays a success state, but it does not send or store messages. Connect it to your own API or form service to handle real submissions.

Customize the template
Everything is in 
index.html
:

Colors and styling: Edit the CSS custom properties near the top of the <style> block, such as --bg, --ink, --orange, and --teal.
Page content: Update the sections with data-page="..." attributes.
Navigation links: Add or edit elements with data-nav="...".
Search descriptions: Update the PAGE_INFO object in the JavaScript to change each page title, sample findings, and item count.
Scout’s behavior and copy: Adjust the JavaScript messages, reactions, timing, and pointer-follow behavior.
Contact handling: Replace the demo submit handler with a real endpoint or form provider.
To add another sample page, add its key and details to PAGE_INFO, create a matching page element such as data-page="faq", and add a link with data-nav="faq".

Project files
text

.
├── index.html   # Complete website template
└── README.md    # Project documentation
Deployment
This is a static site and can be hosted on any static web host, including GitHub Pages. Upload or push 
index.html
 and publish the repository’s root directory; no build command is needed.

License
No license is included. Add a license file before redistributing the project if you want to specify reuse terms.
