# Herald Avvatars — Mechanics (First Draft)

## Core Philosophy

Herald Avvatars are heraldic emblems for the on-chain age. Every token is built around a **centre-piece** that sits at the heart of concentric or geometric tracks.

The defining mechanical choice is the **static vs dynamic** nature of the centre-piece.

## Static vs Dynamic Split

### Static Centre-Piece
- Fixed heraldic charge (lion, eagle, fleur-de-lis, shield, etc.)
- No internal animation
- All motion lives in the surrounding tracks and charges
- Feels like a classic coat of arms brought on-chain

### Dynamic Centre-Piece
- The centre itself contains motion (orbiting dots, rotating elements, pulsing charges, stacked track dots)
- Motion is slow, smooth, and purposeful
- The centre-piece becomes the primary animated focal point
- Still respects heraldic composition rules

## Tracks & Orbital Logic

- Tracks are the concentric or geometric paths around the centre-piece.
- Supported track families (initial):
  - Circles (perfect circles only)
  - Squares
  - Heraldic shapes (shields, lozenges, etc. — later)
- Dots or small charges move along these tracks.
- Movement rules (inherited from Shape Avvatars):
  - Slow smooth color carry / progress
  - No collision/bump motion
  - No instant color changes
  - No duplicate initial stack fills

## Palette System

Palettes are artist-inspired color sets stored on-chain.

- Each palette has a name (artist or heraldic reference)
- Background is usually near-black or deep heraldic color
- Active elements (dots, charges, lines) use the palette's active colors
- Artist names retained on-chain but hidden in UI where possible

Example palettes (to be expanded):
- "Please Respond" palette (near-black bg + 10 active dot colors)
- Classic heraldic palettes (gules/azure/or/vert/sable + metals)

## Composition Rules

- Fixed orbital composition (number of tracks) should **not** be exposed as a metadata trait.
- Tracks trait varies between 3–7 tracks.
- All important elements must respect safe margins for future print use.
- No Gaussian grain, no foreground-lift filters, no SVG alpha/transparency on backgrounds.

## First-Pass Trait Families

- **Centre-Piece Type**: Static | Dynamic
- **Centre-Piece Charge**: Lion, Eagle, Fleur, Shield, etc.
- **Track Shape**: Circles | Squares
- **Track Count**: 3–7 (not exposed)
- **Palette**: Artist/heraldic named palettes
- **Motion Style**: Slow orbital, stacked dots, etc.

## Next Steps

1. Port palette + centre-piece logic from Shape Avvatars
2. Generate first draft SVG previews (static + dynamic versions)
3. Define exact trait JSON schema
4. Begin contract work

---

*This document will evolve as the project matures.*