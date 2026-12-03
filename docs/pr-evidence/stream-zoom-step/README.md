# Stream zoom step evidence

Baseline: `67b702dc`, the head of #1247. After: that head plus this change. Both demo binaries
were built with the branch's pinned Rust 1.99.1 and `--locked -p serein --features demo` on
CachyOS Linux, run with `--demo --demo-call-stream` and an English locale in a nested Xwayland
server (X11 backend) at 744 × 760 points. No account, network or live session was used.

Each capture shows the focused synthetic stream after one XTest wheel-up click over its centre.
This X server delivers that click as about 213 points of scroll, so the factor per click is
larger than a typical 120-point mouse notch: 2.9× before and 1.4× after. At 120 points the
same code gives about 1.8× before and 1.2× after.
