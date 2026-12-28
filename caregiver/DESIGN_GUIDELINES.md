# HappiMinds design system (V37)

## Brand
- Primary pink **#D4046B** (from the logo). Hover #B80359, pressed #9C034C.
- Tints: #FEF5F9, #FDEEF5, #FADBEA, #F5B9D6. Text on pink tint: #8A0446.
- Neutrals: ink #111827, body #374151, secondary #6B7280, line #E5E7EB, ground #F7F7F8.
- Status only (never decoration): success #1F7A4D on #E7F6EE, warning #A15C07 on #FFF4E0, error #B42318 on #FDECEA, info #2F5FA7 on #EAF2FF. SOS red #D92D20.
- Green, amber and blue appear only as status pills and the live indicator. Every control, toggle, progress bar, icon tile and selected state is brand pink.

## Type (Plus Jakarta Sans only; weights 500, 700, 800)
| Role | Size / line | Weight | Use |
|---|---|---|---|
| Title | 24 / 30 | 800 | Page title (h1) |
| Heading | 18 / 24 | 800 | Card and section heading (h2), stat numbers |
| Subhead | 15 / 20 | 700 | List titles, card titles (h3) |
| Body | 14 / 20 | 500 (700 bold) | Paragraphs, buttons, links |
| Caption | 12 / 16 | 500 | Helper text, descriptions under a heading, pill labels |
| Overline | 11 / 14 | 700, caps, +8% | Eyebrows, group titles |
Nothing smaller than 11 and no other sizes.

## Components
- Buttons, 44 px tall: Primary (pink fill), Secondary (pink tint), Outline (white, grey border), Link (pink text). One primary per card.
- Chips 32 px (selected = pink fill). Pills 26 px (neutral by default; ok / warn / bad / info / brand variants).
- Icon button 40 px white circle. Icon tile 40 px, pink tint with pink icon.
- Switch, radio, checkbox, progress ring: pink.
- Radius: 8 / 12 / 20 / 28 / full.

## Screen structure
- Tab roots (Home, Care plan, Patients, Notes, Profile): no back button.
- Every other screen: back pill at top (shows the parent's name), eyebrow, title, caption.
- Sub-screens: Notifications, Notification preferences, Help and support, Language, Edit profile, Devices.
