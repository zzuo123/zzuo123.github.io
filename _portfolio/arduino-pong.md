---
title: Arduino Pong
description: Two-player Pong on an Arduino Nano, with a small color screen and a potentiometer for each paddle.
thumbnail: /assets/images/arduino-pong/board.webp
thumbnail_alt: The Pong circuit on a breadboard, with a small screen and sticky notes marking player A and player B
period: December 2023
context: "CS 335: How Computers Work, UMass Amherst"
stack: [C++, Arduino Nano, Adafruit TFT display]
links:
  - label: Write-up
    url: /projects/arduino-pong/
order: 6
---

[Antonio Ruiz](https://github.com/antonioruiz2606) and I built this for CS 335: Inside the Box: How Computers Work. Each player turns a potentiometer to move a paddle, and the first to 7 points wins.

- **Display:** an Adafruit 3.5-inch 320x480 color TFT touchscreen, driven over SPI.
- **Hard part:** wiping the whole screen limited us to about one frame every three seconds, so the game repaints only the ball and the paddles.
- **Scoring:** the score appears on the screen after each point.
