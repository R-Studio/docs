
# CPU Usage vs. CPU Pressure

CPU usage says how busy the cores are. CPU pressure says whether anyone had to wait for a core.

They measure different things, so they can disagree in both directions:

- **High usage, no pressure.** Eight cores, eight tasks, each running flat out. Usage is 100%, but nobody waits, so pressure is 0.
- **Low usage, high pressure.** Eight cores, and every second forty tasks wake up at once for a short moment, then sleep again. Averaged over the second the cores are half idle, so usage is 50%. But in that short moment thirty-two tasks had to queue, so pressure is high.

The second case is the node. Usage is an average over time, and the average hides the short moments when more tasks want to run than there are cores. Pressure counts exactly those moments.

So usage answers "how much work is the node doing?", and pressure answers "is the work being slowed down?". For spotting a bottleneck, pressure is the one that matters.
