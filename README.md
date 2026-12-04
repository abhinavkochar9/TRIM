<h1 align="center">TRIM: Trocar-Referenced Instrument Motion</h1>
<h3 align="center">for Physically Grounded Surgical World Models</h3>

<p align="center">
  <b>Abhinav Kochar</b><sup>1</sup> &nbsp;·&nbsp; <b>Duy Hoang Ho</b><sup>2</sup> &nbsp;·&nbsp;
  <b>Suraj Kumar Sood</b><sup>1</sup> &nbsp;·&nbsp; <b>Yugyung Lee</b><sup>1</sup><br>
  <sup>1</sup>University of Missouri–Kansas City &nbsp;&nbsp; <sup>2</sup>California State University, Fullerton<br>
  NeurIPS 2026 Workshop on Physical World AI: Geometry, Characteristics, and Multimodal Sensing
</p>

<p align="center">
  <a href="https://openreview.net/forum?id=IwMeT6YZF0"><b>Paper</b></a> &nbsp;|&nbsp;
  <a href="poster/TRIM_poster.pdf"><b>Poster</b></a> &nbsp;|&nbsp;
  <a href="#citation"><b>Cite</b></a>
</p>

<p align="center">
  <img src="media/trim_measure.gif" width="640" alt="Two surgical instruments followed on endoscope video, each with a coloured mask and a keypoint skeleton">
</p>

**Describe surgical instrument motion from the trocar, not from the camera.**
The endoscope moves during surgery, so the same instrument motion looks different from one recording to the
next. Every instrument, though, passes through one fixed point: the trocar, the port where it enters the body.
TRIM puts the coordinate frame there. The result is a metric state, checked against the robot's own sensors,
in which any model's prediction can be expressed and scored.

## The idea

<p align="center">
  <picture>
    <source media="(max-width: 700px)" srcset="media/trim_idea_phone.png">
    <img src="media/trim_idea.png" width="900" alt="Three panels: camera coordinates depend on the view; the trocar is a fixed physical anchor; a state that survives a camera change">
  </picture>
</p>

## On real video

<p align="center">
  <img src="media/trim_measured_still.jpg" width="640" alt="One endoscope frame with both instruments' skeletons, their positions in millimetres, jaw angles, and one entry port drawn as a circle with the shaft line through it">
</p>

One frame of a held-out recording. The state comes from the stereo video (the dataset's annotated keypoints and
calibration), not from the robot: 3-D position in millimetres, jaw angle, and the entry port recovered from
the video (circle) with the shaft through it.

<p align="center">
  <img src="media/trim_ports_3d.gif" width="760" alt="Left: raw endoscope video. Right: the two instrument shafts reconstructed in 3-D, each pivoting about its port">
</p>

The same kind of motion in 3-D, in millimetres. Each shaft pivots about its port, and that fixed point is
where TRIM puts the frame.

## Half a second ahead

<p align="center">
  <img src="media/trim_forecast.gif" width="760" alt="Animated walkthrough: the camera frame, the measured state, the last half-second of motion, the predicted next half-second drawn on the frame, then the true motion">
</p>

A small model (727k parameters) reads the last half-second of measured state, no pixels, and predicts the
next half-second. The prediction is drawn on the frame before the truth arrives, on a camera setup the model
has not seen. The errors on screen are for this clip.
[Full-quality video](media/trim_forecast.mp4)

## What we found

**1. The state agrees with the robot.** Wrist and shaft positions match the robot's kinematics to
1.1–2.2 mm (RMSE), and insertion depth follows the robot's encoder with r ≥ 0.98.
Robot signals are used only to check the video-derived state, never to build it.

**2. Camera-frame models do not beat "predict no motion".** On 14 held-out recording setups, a
camera-frame inverse-dynamics model and a 3-billion-parameter surgical vision-language-action model
(GR00T-H-N1.7, zero-shot and fine-tuned) stay above the persistence floor. Models that see the recent state
history fall well below it.

<p align="center">
  <img src="media/trim_ladder.png" width="820" alt="Bar chart: error at 0.5 s divided by each protocol's own persistence floor. Models without state history sit at or above 1.0; models with state history sit near 0.45 to 0.65">
</p>
<p align="center"><sub>Error at 0.5 s divided by the persistence floor of each model's own protocol; lower is better.
These are stress tests, not controlled architecture comparisons.</sub></p>

**3. Motion is predictable from state.** A GRU that reads 16 frames of state reaches 2.85 mm at 0.5 s on
held-out setups, where persistence is at 6.36 mm.

<p align="center">
  <img src="media/trim_horizon.png" width="520" alt="Line chart of tool-position error against prediction horizon for six methods; the state-history GRU is lowest at 2.85 mm, persistence is at 6.36 mm">
</p>

**4. Geometry is not dynamics.** Released Cosmos-H-Surgical sample clips keep the trocar geometry, yet their
95th-percentile speed and acceleration are about 11× and 31× real motion. Our own
rollouts fail the other way: about 2× too slow.

<p align="center">
  <img src="media/trim_fidelity.png" width="520" alt="Three small bar charts comparing real and generated motion: trocar residual 0.023 versus 0.015, speed 1x versus about 11x, acceleration 1x versus about 31x">
</p>

<p align="center">
  <img src="media/trim_rollout.gif" width="820" alt="Two simulated views side by side: measured motion replayed, and a rollout imagined by the forecaster">
</p>
<p align="center"><sub>One example. Left: measured motion replayed on simulated instruments. Right: a 4 s rollout
imagined by the forecaster from a half-second seed.</sub></p>

**TRIM is an interface for grounding and evaluation, not a training target that improves learning.**
Coordinates, prediction and rollouts are three kinds of correct, and each is scored separately.

**Limits.** Annotated keypoints and stereo calibration, with no learned monocular pose estimator;
34 in-air drill trajectories; no closed-loop policy.

## Poster

<p align="center">
  <a href="poster/TRIM_poster.pdf"><img src="media/trim_poster_preview.jpg" width="420" alt="The TRIM poster"></a>
</p>

## Citation

```bibtex
@inproceedings{kochar2026trim,
  title     = {TRIM: Trocar-Referenced Instrument Motion for Physically Grounded Surgical World Models},
  author    = {Kochar, Abhinav and Ho, Duy Hoang and Sood, Suraj Kumar and Lee, Yugyung},
  booktitle = {NeurIPS 2026 Workshop on Physical World AI: Geometry, Characteristics, and Multimodal Sensing},
  year      = {2026},
  url       = {https://openreview.net/forum?id=IwMeT6YZF0}
}
```

## Credits

- Video frames are from [SurgPose](https://doi.org/10.5281/zenodo.15278516) (Wu et al., 2025), released under
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). They are shown here cropped, with our overlays.
- Models evaluated: Cosmos-H-Surgical and GR00T-H (He et al., 2025), SmolVLA (Shukor et al., 2025).
- The coloured instrument masks in the first clip are for display. The TRIM state is computed from keypoints.

This repository holds the project summary and visuals.
