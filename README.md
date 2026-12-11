# Family Guard

**AI Scam Detection Game** — built for poidh bounty [base/1586](https://poidh.xyz/base/bounty/1586), "Build the best AI scam detection game".

Play it here: https://muiz270899.github.io/family-guard-jebakan/

## What is this?

A full-screen maze game. Guide Sari through a longer hedge maze from the START gate to the destination house. Tempting side paths look like shortcuts but end in dead ends, so a wrong turning only costs the walk back, never points or trust, through morning, afternoon, and lamplit night: fifteen numbered question stones wait along the path, and touching each one opens a message, call, voice note, or video call that the family has received that day. From morning to night, fifteen messages, calls, voice notes, and links arrive on the family's phones: a clinic reminder, a package notice with an attached file, a payment code, a billing notice, a phone call asking for a code, a voice message from a new number, a video call, a family message, and an investment offer.

Some are genuine. Some are scams, including AI voice cloning and an AI deepfake video call. Your job is to protect the family:

1. **Inspect the evidence** — tap at least 2 of the 3 evidence points on the phone screen before you may decide.
2. **Decide** — Safe or Scam.
3. **Respond the right way** — choose the safest response, and guard the family's trust meter.

Scoring: points are paid only when both the decision and the response are right on the first attempt: +100 for the decision, +25 for each piece of evidence inspected, +75 for the response, and +50 perfect-round bonus. If the first attempt is wrong, that round scores exactly zero; the question is asked again until it is answered correctly and the stone opens, but no points for that round are paid. Maximum score 4,500. Family trust rises only on first-try correct answers and falls on mistakes. Ranks from "Needs More Practice" up to "Perfect Family Guardian". After finishing, you can download a score card and share your result. Sharing is dynamic: the score card is generated from your exact final score, rank, and family trust, and the shared link points to a result-tier page under `share/` whose Open Graph preview image changes with your result (perfect, trusted guardian, sharp-eyed protector, rookie defender, or needs more practice).

## Features

- 15 rounds across one day in 3 difficulty phases, 11 scams and 4 genuine messages, including two playable AI voice-cloning audio rounds
- English only
- Large text and large tap targets, designed to be friendly for elderly players
- Works on phone and desktop browsers, keyboard support on desktop
- Gentle original background music generated with WebAudio (no audio files), starting after you begin, ducking during question panels, with one speaker button muting music and sound together; reduced-motion respected
- Longer maze variant: 25 x 61 tiles with many long dead-end trap routes and a START gate
- One HTML game file with no build step and no tracking; local assets in this repository are the two voice-note MP3 files under `assets/`, the favicon and app icons, the web app manifest, the Open Graph images, and the result-tier share pages under `share/`
- Safe simulation: every message, number, link, and code in the game is fictional and nothing is clickable out to a real scam

## Run it locally

Open `index.html` in any modern browser. That is all.

## License

MIT — see [LICENSE](LICENSE).

