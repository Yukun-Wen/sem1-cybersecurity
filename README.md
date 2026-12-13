# sem1-cybersecurity

COSC 723 final-exam review quiz: 500 multiple-choice questions in three rounds.

The question bank (`bank.enc.json`) is encrypted client-side with AES-256-GCM using a key derived
from a passphrase via PBKDF2-SHA256 (600,000 iterations). Only ciphertext is stored in this repository;
the page decrypts it in the browser after the passphrase is entered. Progress is kept in the browser's
localStorage only.
