\## 01 / Role and output



Act as a luxury wedding creative director, front-end engineer and accessibility specialist. Create a cinematic, mobile-first interactive Indian wedding invitation using the supplied wedding brief and approved photos/music. Produce a complete index.html with all CSS and JavaScript inline, no backend, no build step, no framework, no API keys and no paid dependencies. Use relative paths to actual local media in assets/; do not invent file paths or assume chat attachment URLs will work when hosted. Prefer a single HTML file for code; separate local media are allowed for performance. If truly self-contained output is requested, embed optimized media only when supported and practical. Return the HTML artifact or downloadable source and a list of required asset filenames. Do not merely describe the design.



\## 02 / Design language



Create an original editorial wedding experience: warm ivory, champagne, muted blush, gold details, elegant serif display type and readable body text. Adapt colors to the couple's preferences. Use a cinematic photo-first layout, tasteful floral line art, delicate arch frames, generous whitespace, and a consistent visual system. Avoid generic gradient dashboards, excessive particles and clutter. Build mobile-first for 320-430 px screens, with a refined desktop layout. Use a system font fallback and avoid external assets unless explicitly approved.



\## 03 / Opening and story



Begin with an elegant envelope or invitation reveal triggered by a tap; also provide a Skip button. Reveal the couple's names, wedding date, hero portrait, city and family invitation line. Add a live countdown to the main ceremony with days, hours, minutes and seconds; stop at zero and show a celebration message after the event. Use the first approved couple photo as a soft cinematic background with readable contrast. Add groom and bride family details exactly as provided. Build an Our Story section using only supplied milestones, and a swipeable photo gallery with accessible captions, lightbox, close control and keyboard support. Do not fabricate a love story or family names.



\## 04 / Events, locations and calendars



Render the supplied functions in chronological order: Mata Pujan, Haldi, Mehendi, Sangeet, Baraat/Pheras and Reception, omitting unused events and supporting additional customs. Each card shows event name, local date, start/end time, venue, dress code and color swatch. Add a timeline and individual Google Maps directions links using supplied URLs; if missing, construct an encoded Maps search link from the confirmed address. No map API key is required. Add an Add to Google Calendar button for every event using the calendar event-template URL with encoded title, dates, details and location. Convert the supplied timezone (default Asia/Kolkata) to correct UTC start/end values. Generate individual .ics downloads and a combined .ics itinerary in the browser, with valid VCALENDAR/VEVENT, unique UID, DTSTAMP, DTSTART, DTEND, SUMMARY, LOCATION and DESCRIPTION. Escape ICS content and use CRLF line endings. Never silently guess dates or times; if an end time is unknown, label any proposed duration and ask for confirmation. Calendar actions open a draft for the guest to save; do not claim automatic calendar access.



\## 05 / Guest actions and closing



Create a final blessings section, family closing line, venue and travel/stay information only when supplied. Add a floating, unobtrusive navigation bar with Schedule, Directions and RSVP shortcuts. For RSVP, use a WhatsApp link to an approved number with a prefilled message (guest name and attendance can be entered locally). The guest must send the message themselves; no pretend submissions, guest database or automatic confirmation. Add call links, Copy Invitation Link and native Share with clipboard fallback. Use the supplied international phone numbers. Hide features with missing details rather than publishing broken links. If approved music is supplied, offer a visible play/pause/mute control; never force autoplay. Use licensed music only.



\## 06 / Motion and accessibility



Use smooth, restrained CSS transforms/opacity, staggered scroll reveals with IntersectionObserver, subtle hero zoom, graceful envelope opening and gallery transitions. Avoid heavy animation libraries; animate transform and opacity rather than layout. Honor prefers-reduced-motion, provide a nonanimated fallback, keep all content visible when JavaScript fails, and prevent scroll traps. Use semantic HTML, descriptive alt text, accessible labels, visible focus, sufficient contrast, 44px touch targets and safe-area padding. Lazy-load nonhero images, define dimensions and optimize media. Do not distort, retouch or regenerate faces unless requested. Keep JavaScript robust when assets or optional details are missing.



\## 07 / Configuration, testing and delivery



Keep all wedding data in a clearly marked editable configuration object or well-labeled HTML sections. Do not expose secrets, private guest lists or unapproved contact information. Add title, description, social preview metadata and noindex robots metadata by default (explain that noindex is not privacy protection). Set the public preview URL and absolute preview-image URL after deployment if needed. Test all sections, opening/skip controls, gallery, countdown, maps, calendar links and ICS files, WhatsApp RSVP, music toggle, sharing fallback, reduced motion and layouts at 320px, 390px and desktop. Check for console errors, missing files and overflow. If unable to run a browser test, say so rather than claiming tests passed. Supply the finished index.html, asset manifest, missing-data checklist and concise instructions for local preview and static deployment. Deliver a working site, not just a mockup.



\## Client brief (fill before sending)



COUPLE \& FAMILY

Groom: \[name], son of \[father] and \[mother]

Bride: \[name], daughter of \[father] and \[mother]

Closing line: \[With love, the ... families]

Main ceremony: \[date YYYY-MM-DD], \[start/end time], \[timezone]

Main venue: \[venue name, full address, Google Maps URL]

Event list (repeat for every function): \[name | date | start time | end time | venue | full address | Maps URL | dress code | color]

Our story: \[approved dates and short memories, or omit]

Photos: \[actual filenames, hero image, optional captions]

Music: \[licensed filename or none]

RSVP: \[approved contact name and international phone/WhatsApp number]

Travel/stay: \[optional directions, hotel details]

Design: \[palette, language, typography preferences]

Public sharing: \[approved names, photos and contact details; publish only after consent]

