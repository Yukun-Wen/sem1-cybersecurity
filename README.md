# sem1-cybersecurity

COSC 723 final-exam review.

- `index.html`: 500 multiple-choice questions in three rounds (bank: `bank.enc.json`).
- `part2.html`: the 17 Part 2 project questions plus 2 optional ones. Each has a plain-language
  explanation, a memory scene, a diagram, a model answer, cloze and graded recall. The page also has mixed
  quizzes, a timed mock exam and a cheat sheet. Its content is in `part2.enc.json`, with a separate passphrase.

Both content files are encrypted client-side with AES-256-GCM using a key derived from a passphrase via
PBKDF2-SHA256 (600,000 iterations). Only ciphertext is stored in this repository; each page decrypts its file
in the browser after the passphrase is entered. Progress is kept in the browser's localStorage only.
