# Stay Safe Plumbing & Gas QA

## Source / Fact Audit

- PASS: Business name from Facebook, Instagram, Baildon Town Council, Nextdoor and Companies House.
- PASS: Profession/category: plumber / plumbing, heating and gas from Instagram, Baildon Town Council, Nextdoor and Companies House.
- PASS: Phone `07972 637639` from Facebook snippets, Baildon Town Council and Nextdoor.
- PASS: Address `23 Hinchliffe Avenue, Baildon, Shipley, West Yorkshire BD17 6QY` from Baildon Town Council and Nextdoor.
- PASS: Email `staysafepng@outlook.com` from Instagram media caption; `Louismannion@hotmail.co.uk` appears on Baildon Town Council but is not used on site because newer Instagram captions use the Outlook address.
- PASS: Owner/name context: Louis Mannion from Baildon Town Council and review screenshots.
- PASS: Services from Facebook snippets, Instagram bio/captions and Baildon Town Council: boiler installs, servicing, repairs, general plumbing, heating systems, gas safety and landlord certificates.
- PASS: Social links verified: Facebook, Instagram and TikTok from Instagram profile bio links.
- PASS: No prices, review counts, dynamic availability claims or invented certifications were added.

## Testimonials

- PASS: Google review extraction was blocked by Google anti-bot page in this environment.
- PASS: Facebook public recommendations/photos were login-walled.
- PASS: Real review screenshots were found in public Instagram media and used as source material.
- PASS: Featured quote snippets preserve the visible wording and do not invent reviewer names. Dave is used only where the business reply names him in the screenshot.
- PASS: Five-star visual rows are shown only for visible five-star screenshots.

## Images / Layout

- PASS: Real Instagram work photos downloaded and inspected with `research/contact-sheet.jpg`.
- PASS: Hero, recent work and gallery use actual boiler/heating work, not stock images.
- PASS: No vertical source is forced into a low horizontal frame; main gallery cards use tall frames.
- PASS: Repetitive boiler images were limited; promotional graphics rejected.
- PASS: Desktop screenshot: `qa-desktop-2.png`.
- PASS: Mobile screenshot: `qa-mobile-2.png`.
- PASS: Footer/map screenshot: `qa-footer.png`.
- PASS: 3D canvas is present, visible and interactive in screenshot (`qa-hero-2.png`).

## SEO / Links / Schema

- PASS: One H1.
- PASS: Title, meta description, robots, OpenGraph and Twitter metadata present.
- PASS: LocalBusiness/Plumber schema includes NAP, geo, phone, email, area served and sameAs.
- PASS: Phone, email, Facebook, Instagram, TikTok and Google Maps links present.
- PASS: Bottom local SEO map block is directly above footer and uses a Google Maps iframe.
- PASS: Map/contact block has exactly one visible directions action.

## Build / Runtime

- PASS: `npm install` completed.
- PASS: `npm run build` completed after replacing unsupported lucide `Boiler` icon.
- PASS: Playwright screenshot QA completed for desktop, mobile, hero/canvas and footer/map.
- NOTE: Dev screenshots show the Next.js dev indicator in the bottom-left; this is not present in production export.
