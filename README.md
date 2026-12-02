# Season's Greetings, Doctor

An interactive Christmas & New Year greeting for doctors. Each doctor enters their name and photo, decorates a Christmas tree with medical ornaments, plays a short quiz, opens a gift, picks a New Year resolution, and gets a personalised greeting card to download or share.

Everything is in a single file, `index.html`. There is no build step, no server-side code and no data collection.

## The experience

| Step | Screen | What happens |
|---|---|---|
| 1 | **Welcome** | Doctor enters their name (`Dr.` is added automatically) and adds a photo (required). |
| 2 | **Decorate your tree** | Six medical ornaments orbit in a circle. The doctor picks 1–4 of them. |
| 3 | **Season's Greetings** | A Christmas tree decorated with only the chosen ornaments, which swing on the branches. |
| 4 | **Santa's medical quiz** | Five multiple-choice questions with a fun fact after each answer and a score at the end. |
| 5 | **Pick your festive wish** | Six gifts revolve on a 3D merry-go-round. Opening one reveals a wish. |
| 6 | **New Year resolution** | 24 resolutions, shown 6 at a time with a "Show more" button. The doctor picks one. |
| 7 | **Your greeting card** | A 1080 × 1350 PNG card with the doctor's photo, name, wish, resolution and tree. It can be downloaded, or shared on devices that support sharing. |

Design: frosted-glass (glassmorphic) panels on a night-sky background with northern lights, rotating snowflake crystals, golden glowing lights, gold glitter and falling snow. Every screen fits on one phone screen without scrolling.

## Running it

**On a computer:** double-click `index.html` to open it in a browser.

**On a phone (same Wi-Fi as the computer):**

1. In a terminal in this folder, run:
   ```
   python -m http.server 8080 --bind 0.0.0.0
   ```
2. Find the computer's local IP address (`ipconfig` on Windows, the "IPv4 Address" under Wi-Fi).
3. On the phone, open `http://<that-ip>:8080/`.

If the phone can't connect, allow Python through Windows Firewall for private networks.

**Publishing:** upload `index.html` to any static host (Netlify, Vercel, GitHub Pages, your own web server). Use HTTPS so the Share button works on phones.

## Customising

All editable content is at the top of the `<script>` block in `index.html`, under `EDIT CONTENT HERE`:

| Setting | What it controls |
|---|---|
| `CONFIG.year` | The New Year shown on screens and the card (currently `2027`). |
| `CONFIG.footer` | The small line at the bottom of the card, e.g. `'With warm wishes from Team ABC'`. |
| `QUIZ` | Quiz questions. Each has `q` (question), `options` (four answers), `answer` (index of the correct option, starting at 0) and `fact`. |
| `WISHES` | The wishes hidden in the gifts. Keep at least six. |
| `RESOLUTIONS` | Resolution choices, each with an emoji `icon` and a short `text`. They are paged six at a time automatically. |
| `GIFT_COLORS` | Box and ribbon colours of the six gifts. |

The ornament choices are in the `EQUIP` list further down the script. Each `id` must match an ornament drawing in `buildTree()` (`steth`, `syringe`, `thermo`, `pill`, `kit`, `heart`).

Colours, fonts and layout are CSS variables and rules in the `<style>` block. The main colours are at the top under `:root`.

## Privacy

- The doctor's name and photo are only used inside their own browser to draw the card.
- Nothing is uploaded, stored or sent anywhere.
- The only external requests are for Google Fonts (Playfair Display and DM Sans).

## Accessibility and compatibility

- Works in current Chrome, Safari, Edge and Firefox, on phones and desktops.
- If a visitor's device has "reduce motion" turned on, animations and confetti are switched off.
- The Share button only appears on devices that can share image files. Download works everywhere. On iPhone the card can also be saved by long-pressing it.
