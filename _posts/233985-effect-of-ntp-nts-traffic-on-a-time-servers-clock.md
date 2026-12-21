---
title: |-
  Effect of NTP/NTS traffic on a time server's clock
date: 2026-12-21T19:08:00Z
tags:
  - Time
  - Networking
  - NTP
---
While fine-tuning my [time server][1] the other day, I started wondering how much all the NTP/NTS traffic affects the clock itself. How tight is it with and without the load? So I ran a small experiment.

<!-- excerpt -->

The server handles about 15-20k packets per second. That's a fair amount of work, and all of it competes with the timekeeping for CPU and interrupts, adding jitter and noise. But does it actually matter? And if so, how much?

In my setup, [a CM4][2] does all the time work: it reads the GNSS receiver and runs Chrony. So to find out, I moved the public traffic off it. The one rule was that clients mustn't notice, so the traffic went to a machine serving the same quality of time. Then I put it back and, to confirm, moved it away again. Here's the chart from those two days.

![Chrony offsets over two days. Noisier while the server handled 15-20k packets per second.]({{ include "post_ilink" page "chart.png" }})

The difference is clearly visible on the chart, and the raw data (Chrony's tracking values, sampled every 5 minutes) confirms it. With the traffic, the clock is about 2.4× noisier: the RMS of the last offset goes from ~260 ns to 634 ns, and the typical (median) offset from ~165 ns to 385 ns.

The outliers are hit even harder. Without the traffic, not a single sample was over 1 µs and the worst one was ~750 ns. With it, 10 % of the samples were over 1 µs and the worst was 2.7 µs, 3.5× more.

And it's reproducible. The two periods without traffic are practically identical (267 ns vs 256 ns), even though one was during the day and the other mostly at night. So it really is the traffic, not the time of day or something else.

If you're wondering about the big spikes in the RMS offset right at the switches: Chrony's frequency jumped by ~0.7-0.8 ppm each time, most likely because the board's temperature changed with the load, and it took Chrony a few updates to catch up.

To put it in perspective, even the worst sample with traffic, 2.7 µs, is way below what a client over the internet can resolve, because network jitter and asymmetry are tens of microseconds at best. So for NTP/NTS clients nothing changes. But if you care about the clock itself (e.g. for PTP), it pays off to keep the box doing GNSS and Chrony as quiet as possible.

[1]: https://time.cincura.net
[2]: {{ include "post_link" 233969 }}