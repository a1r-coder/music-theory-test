# Music Theory Test App

Interactive quiz app for music theory and music teaching methodology, built as a single self-contained `index.html` (no build, no server, no dependencies).

## Features

- **Two test booklets**
  - 🎼 Musiqa nazariyasi. Solfejio — 101 questions (notes, intervals, chords, modes, tonalities)
  - 📚 Musiqa o'qitish metodikasi — 103 questions (teaching methods, lesson structure, voice & singing)
- **Instant feedback** — correct answer turns green, your wrong pick turns red, +1 point per correct answer
- **Question navigator** — collapsible grid of all questions; green = correct, red = wrong, black = unanswered; click any number to jump
- **Save & resume** — progress is auto-saved to your browser (`localStorage`); leave and continue exactly where you stopped, and your last score is remembered
- **Mobile responsive** — works on phones and desktop

## Usage

Just open `index.html` in any browser, or visit the deployed site.

Questions are answered in a random order each run; the first answer in the source documents is the correct one.
