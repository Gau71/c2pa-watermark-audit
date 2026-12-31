# C2PA Watermark Audit — Demo

A small demo page for my research work on image provenance.

An image can carry a C2PA manifest that says a person made it, and an
invisible watermark that says an AI generator made it. When both are
present and they disagree, it is called an Integrity Clash. This demo
shows how an audit score can combine both signals instead of trusting
only one of them.

## What this demo shows

- Photo upload with a preview, file hash and a C2PA marker check in
  the browser
- Manifest claim vs watermark signal controls
- A live audit score and a simple clash verdict
- Four scenarios: Honest Human, Honest AI, Laundering and Framing
- Results from the paper: detection 61.6% with the fixed rule and
  62.8% with the audit score, 1 of 800 honest photos wrongly flagged,
  and 24% of honest photos made to clash by a copied-noise forgery
- Hindi and English language option

## Note

This is a demo for showing the idea. It is a simulation in the browser,
not a real detector. Real C2PA and watermark checking needs the
experiment code and model weights on a server. Most normal camera
photos do not carry a C2PA manifest, so the check will say no proof
found for them.

## How to run

Open `index.html` in a browser. No build step is needed.
For GitHub Pages, enable Pages on this repository and it will open
from `index.html`.

## Author

Gautam Sahu, School of Information Technology, MITS DU Gwalior.
Guide: Dr. Rajeev Kumar Singh.
