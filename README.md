# Bol Khata - Awaaz se Udhaar Khata
Chhote dukaandaar ke liye voice-first khata app. Bina typing, sirf bolkar entry.

## Kaise Chalayein (Docker)
```
docker compose up --build
```
Fir browser me kholein: http://localhost:8080

## Bina Docker
Sirf index.html ko browser me kholo.

## Core Flow
1. Bolo: Ramu ko 150 rupaye udhaar, chai
2. Confirm karke save
3. Baaki pucho: Ramu ka kitna baaki hai?
4. Paisa mila: Ramu ne 100 diye
5. Yaad dilao: Ramu ko yaad dilao - WhatsApp reminder

## Tech
- HTML, CSS, JavaScript
- Web Speech API (hi-IN) + SpeechSynthesis
- Koi secret / API key nahi hai
