# Funil Webinar Landing Updates

## Overview
- Single-page HTML/CSS/JS landing page that now uses Hubot Sans + Roboto, a hero background image, and updated copy for the WhatsApp eBook lead magnet.
- Introduced a searchable country picker triggered from the WhatsApp input, automatic IP-based selection (via `ipapi.co`), and Brazil-specific masking/validation alongside a 20-second success overlay with a “Voltar” action.
- Added UI polish such as a floating WhatsApp logo, heartbeat CTA animation, framed toast feedback, a longer-lived success screen with reset hooks, and sequential fade-in timing for the logo/title/body/card/terms to register each section gradually.

## Key Changes
1. **Typography & Layout**
   - Swapped in Hubot Sans/Roboto, background wallpaper, new WhatsApp logo asset, and copy updates (“Baixe grátis…” etc.).
2. **Country-aware WhatsApp input**
   - Country selector button, modal with search/list, flag icons via `flagcdn.com`, plus IP-based country guess and Escape-to-close logic.
   - Brazil mask and strict validator (DDD + 9 + 8 digits); other countries capped at 15 digits.
3. **Validation/UX**
   - Orange-bordered invalid fields, toast message toggles (singular/plural), CTA heartbeat animation, and automated reset (20s timeout plus manual “← Voltar”).
   - iOS/mobile-friendly CTA heartbeat runs continuously every 3 s and the success button now invites the user back.
4. **Supporting scripts**
   - Phone formatting helper, modal render/search helper, toast timer, and success reset helper plus longer display time.
5. **Tracking & Metadata updates**
   - Comprehensive `<head>` metadata (SEO, OG, Twitter, favicon, mobile, preconnect) plus canonical/alternate URLs for the pt-BR site version.
   - Added the Plerdy tracking snippet just before `</body>` to capture interaction data.
6. **Navigation polish**
   - Successful submit pushes `/conteudo/3-passos-dobrar-vendas-whatsapp/` into the history state, and the “← Voltar” button returns the URL to `/` while resetting the form.
5. **Tracking & Metadata updates**
   - Comprehensive `<head>` metadata (SEO, OG, Twitter, favicon, mobile, preconnect) plus canonical/alternate URLs for the pt-BR site version.
   - Added the Plerdy tracking snippet just before `</body>` to capture interaction data.

## Assets
- `whatsapp-no-automatico-ebook-feliphequeiroz-bg.jpg` – hero background
- `whatsapp-logo-feliphequeiroz.png` – replaced WhatsApp icon

- Plerdy script appended as the final element in `<body>`.
- History is updated after success and on “Voltar” to keep the URL in sync with the visual state.
- Tokenless IP lookup via `https://ipapi.co/json/`.
- Modal search filter operates on an inline array of 20 countries (Brazil first).
- Success timeout (`setTimeout`) now holds for ~20s before resetting form/selector.

## Context Window Usage
- Current context window usage: **26% used / 74% remaining** (≈66k / 256k tokens).
