# Jefferson Street Sound Museum — Version 11

A multi-page, GitHub Pages-ready redesign inspired by historic Jefferson Street, archival print, neighborhood record shops, and the museum’s living collection.

## Preview

Open `index.html` locally or serve this folder with any static web server.

## Interaction notes

- The top navigation hides while scrolling down and returns while scrolling up.
- “Explore” opens a full-screen, keyboard-accessible navigation drawer.
- The opening screen uses the museum’s vintage poster artwork, with quick links styled as old records.
- The mobile poster now ends directly at its action row, eliminating the former blank space.
- The homepage leads with “Since 2011,” Lorenzo Washington’s official portrait, and an archived Founder’s Letter clearly marked as his words.
- Authentic Jefferson Street Sound Museum long-form and tree logos are used throughout the navigation.
- Record navigation is larger and more legible on desktop and mobile.
- Donation and membership calls to action receive a dedicated “Support the Sound” section.
- The Donate page sends the main button directly to the confirmed Zeffy donation form. Cash App and Venmo have dashboard-ready link slots.
- A floating record follows the visitor after scrolling, opening the museum menu while keeping a Home shortcut close by.
- The homepage Enter record spins in place without floating upward, shrinking, or fading.
- Desktop visitors get responsive hover lift, tilt, photo depth and a warm light-and-shadow wash that follows the pointer and gently ebbs with scrolling.
- The homepage keeps its place while Museum, Legacy, Community, Visit, Events and the Founder’s Letter open in accessible vintage page panels.
- A prominent Next Event feature and printable monthly calendar read from `data/events.json`.
- The Founder’s Letter is now one of the four record links on the opening screen.
- Every record-style control has a rotating vinyl surface while its wording stays upright and readable; motion stops for visitors who prefer reduced motion.
- Every font across the site now uses a minimum 18pt reading size for older visitors, including navigation, record labels, calendars, buttons and footer details.
- Tour availability spells out Tuesday, Wednesday, and Thursday instead of using a shortened day range.
- The “Nashville’s history has a backbeat” feature now places Lorenzo Washington’s image beside the headline within the same desktop view.
- SYMOR is consistently introduced as “Start your month off right.”
- Museum, Legacy, Community, Visit, Events, and Founder’s Letter each have a dedicated page.
- Lorenzo Washington’s full portrait is shown without cropping.
- Lorenzo Washington is presented as Founder, 1943–2026, and no copy implies that he currently runs the museum or leads tours.
- Ryan Washington is listed as Executive Director, with the Board of Directors and Engineer Jarrel Pierson.
- Lorenzo’s achievements are highlighted with links to supporting sources.
- The February 2026 U.S. Civil Rights Trail designation links to the museum’s official Trail page.
- The Visit page includes accessibility information, an on-site Google appointment schedule slot, and a group request form for 10 or more visitors.
- The phone number is intentionally omitted until the museum provides its new number.
- Rentals, Podcast, and Caregiver Corner remain accessible from the museum navigation and footer.
- Story sections fade into view; motion is removed when a visitor prefers reduced motion.

## Editor dashboard

The repository includes `.pages.yml` for [Pages CMS](https://app.pagescms.org). After the repository owner installs the Pages CMS GitHub App for this repository, multiple editors can sign in individually or be invited as email collaborators.

Editors can update:

- `data/events.json` for the homepage, Events page, and printable calendar;
- `data/site-settings.json` for the Zeffy, Cash App, Venmo, Google appointment schedule, tour payment, and group-tour routing links.

Visitor booking details must remain in Google Calendar and museum email, not in this public repository.

## Connections still required

- Paste Ryan Washington’s public Google Appointment Schedule embed URL into `google_appointment_url`.
- Put the separate tour-payment URL in the Google schedule description so it is included in booking confirmations.
- Add the confirmed Cash App and Venmo links when supplied.
- Configure a Gmail filter in Ryan’s account to forward museum booking notices to `jpeventproductions@gmail.com` after Google verifies that forwarding address.

## GitHub Pages

Publish the repository from the `main` branch and root folder in **Settings → Pages**.
