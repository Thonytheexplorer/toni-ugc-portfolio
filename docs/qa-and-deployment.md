# QA and deployment acceptance checklist

Proposed acceptance criteria for a future recovered source build. No tests have been executed on the live application as part of this documentation update.

- Desktop, tablet and mobile: no clipped content, horizontal overflow or unusable navigation.
- Visual parity: compare fonts, colors, spacing, transitions and original media to production.
- Gallery: keyboard/touch controls, focus management, close behavior and appropriate image alternatives.
- Video: correct asset, poster, playback, captions, mobile behavior and no unintended duplicate tracks.
- Localization: test English, Finnish, Russian, Brazilian Portuguese and Spanish across all visible copy, popups and contact states; direct language links and saved preference.
- Social links: verify both accounts and external navigation.
- PDFs: correct labels, meaningful PDF metadata, accessible links and successful opening.
- Contact: required fields, success/error state, delivery and anti-spam behavior; no sensitive analytics payload.
- Analytics: no analytics before consent where required; test consent withdrawal, section views, video engagement, photo opens, social clicks, downloads and contact actions.
- Performance: optimize images/video, avoid unnecessary preload, support reduced motion.
- Security: no keys, credentials, personal contact data or unauthorized media in Git history.
- Deployment: verify framework, lockfile, build command, output directory, host, HTTPS and domain mapping; use preview deployment before production.
- Rollback: preserve existing production and record deployment version before switching.

## Suggested repository structure after source recovery
Actual framework layout must follow recovered source; the following is conceptual only.
- docs/ : project history, requirements, content, QA
- application source and dependency manifest : original implementation
- public media or licensed external asset references
- localization resources and subtitles
- environment example containing variable names only
- build and deployment documentation

No source code or assets have been fabricated to fill the missing folders.
