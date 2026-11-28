# Daksh Prajapati — Portfolio

A standalone, Cohesion-inspired website. No Lovable subscription, API, Node installation or build dependencies required. Uses semantic HTML, CSS, JavaScript and local optimized images. Public Sans is requested from Google Fonts, with Arial as an offline fallback.

## Preview locally
Open index.html in Chrome, or run `python -m http.server 8000` from this folder and visit http://localhost:8000. The local HTTP server is recommended for testing links and clipboard behavior.

## Deploy to Vercel
1. Extract the archive. Upload the contents of the project folder to a new GitHub repository.
2. Import that repository in Vercel. Select the Other framework preset; leave build command and output directory unset (static site).
3. Deploy. The nested project page is a real HTML page and needs no SPA fallback.

## Customize
- index.html: main layout, bio, contact, links.
- script.js: tools, skills, milestones, game lists and interaction logic.
- style.css: colors, typography, responsive styling and animations.
- projects/threadscout/index.html: case study.
- assets/: original-inspired SVG geometry, optimized supplied portrait, logo, cropped screenshots and favorite game artwork.

## Before public deployment
The public ThreadScout repository URL was verified and is linked directly from the case study: https://github.com/Daksh-1305/ThreadScout. Check your right to publish the supplied game artwork and logo assets. See V1.4 notes for the game artwork status. Tool marks are locally drawn approximations, not exact official logos. The portrait is the generated lavender version you approved. Original reference video and original full screenshots are intentionally excluded from the deployable website. The website is a new implementation inspired by Cohesion, not an export or pixel-identical replica; exact Framer animation timing was not available. Design reference: Cohesion by Cristian Mielu (https://cohesion.framer.ai/). Attribution is retained here; the visible footer credit was removed at the owner’s request. No claims of real-time creator analytics; milestones are historical.

## V1.1 updates — November 2026
- Updated milestones: 1,200+ followers and 2.11M+ pinned post views; 19K+ likes and 500+ replies, rounded from a public profile mirror snapshot (2,117,525 views, 19,045 likes, 513 replies). Not live analytics. Pinned post: https://x.com/dakshprajapat05/status/2122336638634197113
- Added LinkedIn and Discord to the homepage footer.
- Fixed case study Home link and expanded click targets.
- Say Hello opens the X profile in a new tab, where visitors can select Message if allowed. Direct composer needs the verified numeric X user ID; replace both Say Hello hrefs with `https://x.com/messages/compose?recipient_id=YOUR_NUMERIC_X_ID` once confirmed. Preserve the profile link as a fallback.

## V1.2 updates
- Both Say Hello links now open the X DM composer using the numeric account ID supplied by the owner. The ordinary X social profile link remains unchanged. X login and message permissions may affect access.
- Contact Me retains the default mailto link and Copy email button, and adds a separate Compose in Gmail link opening a new tab.
- Existing styles, layout, animations, metrics and other links are unchanged.

## V1.3 updates
- Added Framer and X flip cards with original inline vector brand approximations; seven-tool responsive grid.
- The case study View on GitHub button opens the verified public ThreadScout repository directly.
- Removed the visible Cohesion credit from both pages.
- Added a compact cinephile gallery for anime, web series and movies with original vector illustrations; no specific favorites assumed.

## V1.4 updates
- Added Currently Exploring: AI, software development, game development and creative development. These are learning interests, not expertise claims.
- Consolidated gaming into a single compact horizontal gallery with three marked favorites, Minecraft and the eight other previously listed titles. Supports scroll, swipe, keyboard scrolling and arrow controls; replaced the old autoplay gallery with user-controlled motion.
- Cinephile content is a compact row of three interests. Footer links updated to reach both sections.
- The three supplied game images are local. Network download of additional official artwork was unavailable; the remaining titles use deliberate text cards, not fabricated official artwork or unverified hotlinks. To add covers later, place permitted images in assets/ and set the corresponding second value in the games array in script.js.
- Official artwork reference sources: https://www.minecraft.net/en-us/article/key-art-update ; https://store.steampowered.com/app/6860/ ; https://store.steampowered.com/app/203140/ ; https://store.steampowered.com/app/70/ ; https://store.steampowered.com/app/883710/ ; https://store.steampowered.com/app/12210/ ; https://store.steampowered.com/app/271590/ . Check artwork usage rights before publishing.

## V1.5 updates
- Replaced the game-development exploration card with AI & Social Media Automation.
- Preserved seven core flip cards; added eight compact square experimental-tool tiles (Buffer, Lovable, NotebookLM, Higgsfield, OBS Studio, Figma, MSYS2, Metricool) in side rails that stack below on smaller screens. These indicate exploration, not mastery. Icon marks are illustrative inline vectors rather than verified official brand assets.


## V1.6 updates
- Featured project hover now softens only a dedicated backdrop layer. The actual ThreadScout logo and screenshot remain fully opaque and above the overlay.
- All 13 game cards have local cover artwork; added Assassin’s Creed: The Ezio Collection and labeled Half-Life 2 to match the supplied cover. Three favorite indicators remain unchanged. Covers are user-supplied, optimized as WebP; confirm usage rights before public deployment.
- The standalone preview embeds every new cover. The deployment ZIP retains the separate project case-study route.

## V1.6.1 updates
- Stack cards automatically flip back after five seconds, reset when another card is opened or when My Stack leaves the viewport, and can still be flipped back manually. Existing design and other interactions are unchanged.
