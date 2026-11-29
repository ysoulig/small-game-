# Cozy Cafe

A cozy browser-based cafe mini-game where you can play as a **Customer** managing a coin budget and mood cravings, or work a 4-order shift as a **Barista**.

## Features

- **Two Playable Roles:**
  - **Customer Mode:** Start with a **25.0C** coin budget, customize items with prep toggles (`standard`, `warmed up`, `extra sweet`, `extra cozy`), and match the 4-stage mood craving bar (`Pastries` → `Drinks` → `Desserts` → `Any Treat`) to reach 100% mood before checking out. Going over budget triggers a playful unpaid-tab alert receipt.
  - **Barista Mode:** Complete a 4-order shift by matching incoming order tickets accurately onto your tray and logging your completed shift.
- **3 Menu Categories:** Browse **Pastries**, **Desserts**, and **Drinks** (12 custom pixel treats total).
- **Receipts & Cafe Clipboard:** Generate itemized `.txt` receipts after orders or shifts, rate your experience (1–5 stars), and pin notes to the persistent local Cafe Clipboard.

## File Structure

```text
├── index.html      # Main cafe game
├── glossy.html     # Alternate glossy pastel UI theme
├── image/          # Custom pixel food & drink sprites
└── README.md
