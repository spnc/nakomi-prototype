# NAKOMI — Interactive Prototype

A mobile-first, self-contained prototype of NAKOMI (AI digital companion).
Realizes the care loop: onboarding lore → naming → feed/play/discipline/lights/heal →
emergent mood + personality → mortality → memorial + generational imprint.

Behavior logic is a faithful client port of the NAKOMI behavior engine
(needs timers, mood precedence, 7-day personality EWMA, death-hazard curve, imprint seed).

Single file. No build step. Open `index.html` (or the hosted URL) on any phone browser.
Production target is Expo / React Native per the TRD; this is the evaluable prototype layer.
