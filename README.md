<p align="center">
  <img src="assets/banner.png" alt="Building autonomous embedded systems" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/focus-computer%20vision-3b82f6?style=for-the-badge">
  <img src="https://img.shields.io/badge/target-on--device%20%2F%20edge-22d3ee?style=for-the-badge">
  <img src="https://img.shields.io/badge/building-SortSense-7c3aed?style=for-the-badge">
</p>

---

### Real-time computer vision that has to work on a box, not in a datacenter. <img src="https://flagcdn.com/24x18/it.png" alt="Italy" width="24" height="18">

I build embedded AI systems end to end &mdash; data, model, decision policy, and the unglamorous reliability work that decides whether any of it survives outside a notebook.

Right now that means **SortSense**: an on-device vision pipeline for waste sorting.

<p align="center">
  <img src="assets/pipeline.png" alt="SortSense pipeline: detect, gate, classify, decide, log" width="100%">
</p>

---

### Where it actually stands

| Measurement | Result |
|---|---|
| Classifier, 6 classes, frozen test set | **macro-F1 0.968 &plusmn; 0.010** across 3 seeds |
| Detector hit-rate after license migration | **88.8%** (up from 81.2%) |
| Contamination rate vs. naive top-1 decision | **&minus;68%** |
| Average decision cost vs. naive top-1 | **&minus;44%** |
| Automated regression suite | **16 / 16 passing** |
| Unattended camera loop | 3000-frame soak, no sustained memory growth |

These are from my own held-out evaluation, not a leaderboard. Rejection rate went *up* 51% to buy that contamination drop &mdash; that trade is deliberate, and it is the entire point of the system.

<details>
<summary><b>How the pipeline is put together</b></summary>

<br>

- **Class-agnostic detection** isolates the item. No background subtraction, no assumption of a fixed rig or a neutral backdrop &mdash; the thing has to work on a real bin in a real room.
- **Crop quality control** runs before anything expensive does. Bad framing, bad focus, bad size: rejected early, cheaply.
- **Temporal stability gating.** A decision only fires once the object has stopped moving across consecutive frames. Cheap to compute, and it removes most spurious triggers before the classifier ever sees a frame.
- **Classification** over the stabilised crop.
- **Cost-aware decision policy** with asymmetric, per-class thresholds. Pushing a wrong item into a clean stream costs far more than sending a good item to residual, so the thresholds are not symmetric and were not hand-guessed &mdash; they are calibrated against that asymmetry.
- **Local crop + metadata logging from day one**, so real-world data starts accumulating *before* the model needs it rather than after.

</details>

<details>
<summary><b>Engineering decisions I'd defend in an interview</b></summary>

<br>

- **Migrated the detector to an Apache-2.0 model behind an adapter interface.** An AGPL-3.0 dependency sitting in the perception layer is a licensing landmine for anything commercial. The adapter meant six consumer modules changed and the product logic changed zero. Hit-rate improved as a side effect.
- **Chose 6 explicit classes over "5 classes + a rejection bucket."** Measured, not assumed: residual waste has its own visual signature &mdash; it is not merely "low confidence on everything else." The rejection formulation was roughly 4.5&times; worse at equivalent coverage.
- **Audited label quality across the entire dataset and applied the corrections by hand.** Dominant failure mode: glossy and laminated packaging read as paper.
- **Deprioritised cloud and active-learning infrastructure I had already built**, because it had been designed ahead of the data volume that would justify it. Building downstream infrastructure before the upstream data exists is a way to look busy, not a way to be right. That one cost me an honest review to admit.

</details>

<details>
<summary><b>Known limits (because a metric without a caveat is marketing)</b></summary>

<br>

- The decision thresholds are calibrated and evaluated on the same validation split &mdash; an optimistic upper bound, not proof of generalisation. Re-validation against live data is queued.
- The cost asymmetry driving those thresholds is a stated assumption, not yet confirmed with a real waste-management operator.
- Full hardware acceleration is blocked on target hardware I do not physically have yet. The logic is validated on a live webcam feed end to end; the speed work is not.

</details>

---

### Selected work

**[SortSense](https://github.com/XYZ-edm/sortsense)** &mdash; real-time waste sorting with on-device computer vision.
Detection, classification, and a cost-aware decision policy that knows when *not* to trust itself.
Full architecture write-up, measured results, and declared limits in the repo.

<sub>Model weights, calibrated thresholds, and training data stay private. The engineering is the part worth reading.</sub>

<br>

**[NeuroDrive](https://github.com/XYZ-edm/neurodrive)** &mdash; a maze you escape with your mind.
Continuous mental state drives the throttle; discrete blinks steer. Splitting the two is the whole trick &mdash;
concentration is a decent dial and a terrible button, which is where most BCI demos fall apart.
The game never touches hardware: it polls one JSON endpoint, so any device that can serve that contract can drive it.

<sub>Runs with a synthetic source, no headset required. 8 / 8 contract tests, zero dependencies, and the autopilot clears the maze on exactly 7 blinks every run &mdash; the cheapest possible proof the turn queue never drops or doubles an event.</sub>

---

### How I got here

January 2022: first LED, first burnt-out resistor &mdash; in that order. Then Arduino. Then boards I had no business touching. Then a robotics hackathon in Genoa, where I placed in one of the two tracks. Then Raspberry Pi, then training my own models, then applied machine learning and signal processing for human-behaviour research.

Five years, self-taught, no team. The next step is the one I have been aiming at the whole time: building a company.

---

### Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX%20Runtime-005CED?style=flat-square&logo=onnx&logoColor=white)
![NVIDIA Jetson](https://img.shields.io/badge/NVIDIA%20Jetson-76B900?style=flat-square&logo=nvidia&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=flat-square&logo=arduino&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

### Open to

Technical conversations, collaboration on embedded and edge AI, and people who want to build something that actually ships.

Actively looking for a **co-founder** to build a company around this. If you have complementary skills &mdash; go-to-market, hardware ops, fundraising &mdash; and want to build something real rather than talk about it, reach out.

**Email:** xyzrasp@gmail.com

<br>

> *"If you want it now, that's why you'll have it later."*
