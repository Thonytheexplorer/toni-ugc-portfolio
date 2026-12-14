# Toni Pitt UGC portfolio: detailed project handover

Updated 14 December 2026. Historical requirements and reported functionality are distinguished from verified source code. This is a documentation archive, not an export of the live application.

## Identity and positioning
- Creator brand: Toni Pitt.
- Canonical site: https://tonipitt.site/
- Instagram and TikTok: @tonipitkyanen.
- Goal: secure paid UGC, product content, modeling and brand collaborations.
- Niches: fitness, travel, outdoor, skincare, beauty, wellness, fashion, food and lifestyle.
- Differentiator: Finnish international creator with more than seven years of marketing experience, combining creative production with understanding of performance advertising.
- Deliverables: product demonstrations, reviews, lifestyle photography, short-form videos, Reels, TikTok and paid-ad creative.
- Keep this project independent of the professional marketing site and repository.

## Experience and page structure
Historical October notes describe an interactive portfolio with zoom/depth transitions, UGC video cards, photo gallery, “Hi, I’m Toni”, “Why Toni?”, fun facts, social links and contact/media-kit actions. Prior documentation identifies Syne and Manrope typography; verify against actual CSS. Four UGC photos were reported in October; later notes mention eight gallery photos. Do not treat either count as a verified current inventory.
- Provide accessible video controls, captions, responsive sizing, keyboard-accessible photo overlays and reduced-motion behavior.
- Keep photography and video assets optimized without degrading creator work.
- December update: plain text links beneath Instagram and TikTok, labeled “Modeling portfolio” and “Media kit”. Correct misleading PDF title metadata; preserve original content.
- Preserve the original live design when recovering code; accessibility and performance suggestions above are proposed improvements, not claims of existing implementation.

## Known video examples
October 14 historical snapshot: RevolutionRace winter, ELIXIA HIIT, IDEAL OF SWEDEN, Ella Baché lotion.
Other project discussions mention strawberry picking and Ca-ri-O-ca swimwear. Treat these as additional content candidates, not a confirmed current live list. Exact filenames, URLs, duration, poster frames, subtitles and rights are outstanding. Do not imply paid sponsorship unless verified.

## Localization
Header language labels: English, Suomi, Русский, Português, Español. Portuguese is Brazilian Portuguese. Historical behavior: direct links such as ?lang=fi, remembered selection, translated page content, overlays/popups and contact form, corresponding video subtitles. Extra English subtitle track was removed. Verify all five locales and actual query parameter values before deployment.

## Contact and resources
Social profiles:
- https://www.instagram.com/tonipitkyanen/
- https://www.tiktok.com/@tonipitkyanen
Contact form and media-kit actions exist in historical notes. Exact recipient, form backend, validation, spam controls and delivery configuration are unverified. Keep private contact details and credentials outside Git.
Modeling portfolio PDF and media kit PDF are expected resources; original binaries are not available in this archive.

## Analytics and privacy
Separate GA4 property for tonipitt.site, measurement ID G-JTWL7XXWX2. Prior notes describe consent-gated analytics for section views, video engagement, photo opens, social clicks, downloads and contact actions. Do not send names, email addresses or messages from contact forms into analytics. Exact event names, parameters, consent implementation and tag deployment require source verification. Public measurement ID is not a secret.

## Infrastructure
Namecheap and HTTPS were reported in previous notes. Original hosting workspace, source repository, runtime/framework, package manager, build/deploy commands, environment variables and DNS configuration are not confirmed. Do not infer them or change DNS. This repository is public; no unpublished assets or credentials should be committed.

## Recovery priorities
1. Locate original source or export from original builder/hosting account.
2. Recover licensed media, original PDFs, subtitle tracks and translation dictionaries.
3. Identify hosting and form integrations; document environment variable names without values.
4. Preserve source, dependency lockfiles and deployment instructions.
5. Test all routes, mobile/desktop layouts, localization, PDF actions, form delivery and consent.
6. Compare against production before any deployment.
