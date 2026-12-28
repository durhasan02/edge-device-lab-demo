# Edge device lab • Running tests on real boards

A browser-based tool that sends vision jobs to edge boards, collects the measurements and compares them.

I worked on an existing prototype and got it running on real hardware: a Jetson Orin Nano Super and a Raspberry Pi 5 with a BrainChip Akida accelerator.

## What was added

| Problem | Result |
| --- | --- |
| A board loses its network during a job | The job continues when the board returns. Tested on a Jetson with outages of 60 seconds and 4 minutes |
| A board reports a power mode it is not really using | The actual clock and core state is checked before measuring |
| A result is labeled with the wrong precision | A job runs only with the precision that was requested |
| Labeled data has to come from another program | Video labeling with SAM 2 now works in the browser |

---

[Durhasan Yazğan](https://github.com/durhasan02) · Spikedge internship, 2026. Public summary only. The source code and internal design remain private.
