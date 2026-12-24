# The Golden Lamp Caper — Interactive Digital Broadway Playbill

## Goal
Create a mobile-first "virtual" stocking stuffer for **Zuko** and **Zayden**—accessible via a printed QR code—that gives them an interactive, hour-long Broadway mashup musical they can read, act out, and sing along to on their phones, leading up to a real-world Golden Ticket surprise.

## What Was Built
A self-contained, single-file web application (`index.html`) with zero backend dependencies, designed for instant static hosting (GitHub Pages, Netlify Drop, etc.).

### Key Features
* **7-Page Broadway Playbill Layout:**
  1. **Cover:** Custom illustrated poster art, quick-start buttons, and Director's Note.
  2. **Cast & Characters:** Over-the-top Playbill bios and a character-doubling roster for **Zuko** (5 roles), **Zayden** (5 roles), and **Dad** (4 villain cameos).
  3. **Acts & Scenes:** Full synopsis of all 20 scenes across Act I and Act II with tap-to-jump navigation.
  4. **Musical Numbers:** Directory of all 15 original parody songs modeled on *Seussical*, *Anything Goes*, *Charlie and the Chocolate Factory*, *Oliver!*, *A Christmas Story*, *Holiday Inn*, *Aladdin*, and *The Lion King*.
  5. **Script & Karaoke:** Interactive read-along script with role-highlighting filters (`ALL`, `ZUKO`, `ZAYDEN`, `DAD`) and an embedded karaoke player.
  6. **Playbill Ads & Reviews:** Humorous fake Broadway sponsors and rave press quotes.
  7. **The Surprise!:** An animated velvet curtain reveal with Broadway fanfare, confetti, and a customizable **Golden Ticket** voucher (editable via *Parent Mode*).
* **Interactive Intermission:** Built-in 5- and 15-minute snack break countdown timer plus a 3-question show trivia game between Act I and Act II.
* **Built-In Karaoke Synthesizer:** Uses the browser's Web Audio API to play backing tracks and guide melodies for all 15 songs—complete with tempo controls (`0.75x`, `1.0x`, `1.2x`), a Guide Melody toggle, and incremental word-by-word lyric highlighting.

## Quick Hosting
1. Upload `index.html` to a public GitHub repository and enable **GitHub Pages** (or drag and drop the folder onto **Netlify Drop**).
2. Generate a QR code pointing to the live URL and print it for their stockings.