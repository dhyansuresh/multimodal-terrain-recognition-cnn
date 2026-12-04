# Ankle angle and terrain recognition from wearable IMUs

Undergraduate research at UCF, supervised by Dr. Sy Nguyen,  Rehabilitation Engineering & Assistive Device Lab.

Real time estimation of the right ankle angle from two IMUs (foot and shank), as a control
signal for a prosthesis. The project goal extends this to terrain recognition and
prediction (level ground, ramps, stairs) for safe robotic and wearable mobility.

**Status:** active research, private. Results are not validated and are not for citation.

No data is stored in this repository.

* **Lab recordings** (`data/`): kept locally only, not committed.
* **Camargo et al. (2021)**, "A comprehensive, open source dataset of lower limb
  biomechanics in multiple conditions of stairs, ramps, and level ground ambulation and
  transitions", *Journal of Biomechanics*. Download the subject folders (`AB06`, ...) from
  the dataset's official page and set their location in `datasets.json`.

  * Estimation is IMU only. The OpenSim reference is used for scoring, never to set a sign,
  offset, delay, filter setting or weight.
