---
title: |-
  My time server knows I left the door open
date: 2026-12-23T12:26:00Z
tags:
  - Time
  - Networking
  - NTP
---
When I published the [previous post][1], I realized I had another interesting observation to share. It comes from an experiment I did completely unintentionally.

<!-- excerpt -->

I was doing some work in my server room, and after I finished, I was "surprised" to see this on my [time server charts][2] (both lines in ppm).

![Chrony frequency and NAV-CLOCK.clkD, both in ppm, with a sudden bump in the middle.]({{ include "post_ilink" page "chart1.png" }})

Initially I thought it was weird, because I hadn't touched the time server at all, physically or remotely. So why the bump?

And then it hit me. The door!

At this time of year the server room sits at a stable 20–22 °C, while the basement around it is about 10–15 °C and swings more with the outside temperature. Doing my work meant having the door open for a while, so the room cooled down. And sure enough, the temperature chart agrees: a drop of about 3 °C.

![Server room temperature in °C, with a sudden dip in the middle.]({{ include "post_ilink" page "chart2.png" }})

It's basically a mirror image. The temperature goes down, the frequency goes up. I close the door, the room warms up, and the frequency goes back down.

We all kind of know that an oscillator's frequency depends on temperature. That's why we have *Temperature-Compensated Crystal Oscillators* (TCXO) and *Oven-Controlled Crystal Oscillators* (OCXO). The CM4 my time server runs on has nothing that fancy, just a plain crystal, and it felt the cold right away. Chrony itself couldn't care less about the temperature. It just noticed that the clock was suddenly ticking at a slightly different rate and corrected for it. The orange line is that correction at work.

The green line is the oscillator in the NEO-F10T GNSS receiver. That one is a TCXO, and it shows. The CM4 moved by about 0.6 ppm, while the receiver barely noticed with about 0.04 ppm. Turns out the "TC" in TCXO is not just marketing.

No lab, no fancy equipment, just a door left open. Isn't it nice? I always like it when something I "know" plays out right in front of my eyes in the real world.

[1]: {{ include "post_link" 233985 }}
[2]: https://time.cincura.net