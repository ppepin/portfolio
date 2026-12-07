---
title: "CircuitPython on the Circuit Playground Bluefruit"
date: 2026-12-07
summary: "What I learned about programming an nRF52840 microcontroller while bringing my Christmas Cats snow globe back to life."
---

When I built my digital snow globe in 2019, I was just getting started with CircuitPython. I used an Adafruit example project pretty much as it came. This time I ported it to CircuitPython 10 and refactored the code to respond to more inputs, cycle through multiple photos, and change how the snow falls and piles up.

I ran both versions on Adafruit’s Circuit Playground Bluefruit, a board built around Nordic’s nRF52840 Arm Cortex-M4 microcontroller. The board shows up over USB as a drive called `CIRCUITPY`, so I could edit `code.py` and see the result on the TFT Gizmo as soon as I saved. [Adafruit’s board guide](https://learn.adafruit.com/adafruit-circuit-playground-bluefruit/guided-tour)

<div style="display: flex; flex-wrap: wrap; justify-content: center; gap: 1rem; margin: 1.5rem 0;">
  <figure style="width: 258px; max-width: 100%; margin: 0;">
    <img src="../../images/circuit-playground-bluefruit.jpg" alt="Close-up of the Circuit Playground Bluefruit board connected over USB." width="675" height="900" loading="lazy" style="display: block; margin: 0 auto;">
    <figcaption style="margin-top: 0.4rem; text-align: center; font-size: 0.85rem; font-style: italic;">The Circuit Playground Bluefruit board.</figcaption>
  </figure>
  <figure style="width: 258px; max-width: 100%; margin: 0;">
    <img src="../../images/christmas-cats-tft-gizmo.jpg" alt="A cat in a holiday outfit on the TFT Gizmo, with snow accumulating at the bottom of the screen." width="675" height="900" loading="lazy" style="display: block; margin: 0 auto;">
    <figcaption style="margin-top: 0.4rem; text-align: center; font-size: 0.85rem; font-style: italic;">A holiday portrait on the TFT Gizmo.</figcaption>
  </figure>
</div>

The fun part was turning sensor readings into something you could see. The original already used the accelerometer to clear the snow when you shook the board. I kept that behavior and made a shake advance to the next photo, too. I added a microphone input that measures the room’s sound level at startup and uses a jump in volume to send the flakes sideways. Blowing toward the board makes a gust, and a loud sound can do the same thing.

<figure style="max-width: 258px; margin: 1.5rem auto;">
  <img src="../../images/christmas-cats-demo.gif" alt="The TFT Gizmo snow globe animates falling snow over a holiday cat portrait." width="258" height="460" loading="lazy" style="display: block; margin: 0 auto;">
  <figcaption style="margin-top: 0.4rem; text-align: center; font-size: 0.85rem; font-style: italic;">The Christmas Cats snow globe running on the TFT Gizmo.</figcaption>
</figure>

Memory was the most interesting constraint. The display needs a 240 × 240 bitmap for each portrait, and allocating a fresh bitmap and palette on every switch could exhaust the board’s available memory. I re-used the same bitmap and palette and loaded the next portrait into them. That let me cycle through six portraits of Gus and Lucky while the snow kept falling.

[Browse the Christmas Cats source on GitHub](https://github.com/ppepin/christmas-cats).
