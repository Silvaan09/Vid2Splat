# vid2splat

Turn a phone video into a 3D Gaussian Splatting scene, with the camera poses estimated by a visual odometry / SfM pipeline written from scratch instead of COLMAP.

<p align="center">
  <img src="assets/kitchen_flythrough.gif" width="270" alt="Fly-through of a Gaussian Splatting scene of a kitchen, trained from a phone video">
  <br>
  <em>45 seconds of phone video, posed by vid2sfm and trained into a million Gaussians by
  sfm2splat on a 4 GB laptop GPU.</em>
</p>

<p align="center">
  <strong><a href="https://silvaan09.github.io/Vid2Splat/">Fly around this scene in your browser</a></strong>
  (32 MB download)
</p>

This repository ties together two standalone projects, included as git submodules:

| Repo | What it does |
|---|---|
| **vid2sfm** | Video → camera poses + sparse point cloud, exported in COLMAP format |
| **sfm2splat** | COLMAP-format scene → trained Gaussian Splatting scene, with evaluation |

This page shows how they fit together and what comes out at the end.

## How it fits together

```mermaid
flowchart LR
    V[Phone video] --> F[Frames]
    F --> S[vid2sfm]
    S -- "focal length, poses,<br/>sparse points<br/>(COLMAP format)" --> T[sfm2splat]
    F -.-> C[COLMAP]
    C -. "reference poses<br/>for comparison" .-> T
    T --> O["Gaussian splat<br/>viewer · fly-through · metrics"]
```

1. **vid2sfm** keeps the sharpest frame of each interval, estimates the camera's focal length
   from the frames, then a pose for every frame and a sparse point cloud: SIFT matching, PnP
   tracking against a local map, local and global bundle adjustment, which also refines the
   focal length. The focal length estimate, map, keyframing and bundle adjustment are written
   here; OpenCV supplies SIFT and the two-view, PnP and triangulation solvers.
2. **sfm2splat** initializes Gaussians from the sparse points, trains them on the frames with
   [gsplat](https://github.com/nerfstudio-project/gsplat)'s rasterizer, scores the result on
   held-out frames and exports it for a browser viewer.

The COLMAP file format is the contract between them, so either side can be swapped: COLMAP can
stand in for vid2sfm as the reference pose source, and any splatting code can read what vid2sfm
writes.

COLMAP is not needed: vid2sfm finds the focal length in the video itself, from how matching
points move between frames (it assumes the principal point at the image centre and no lens
distortion, which fits phone video). COLMAP runs only as the reference for the comparisons
below. For those, vid2sfm can also take COLMAP's intrinsics and undistorted frames, so that both
pose sources see identical images and differ only in poses and points.

## Results

### A phone video, end to end

<p align="center">
  <img src="assets/kitchen_heldout.jpg" alt="Two pairs of images: a held-out frame of the kitchen video next to the trained scene rendered from vid2sfm's pose for that frame">
  <br>
  <em>In each pair, left: a video frame held out of training. Right: the trained scene rendered
  from the pose vid2sfm estimated for that frame.</em>
</p>

225 frames from a 45 s 4K video, 5 per second. COLMAP registered 212 of them; vid2sfm
registered 192 of those in 85 s, with camera positions within 0.23% of the scene radius of
COLMAP's and orientations within 0.12° (median). Both pose sources then trained on the same 168
frames at 720×1287 and were scored on the same 24 held-out ones:

| Pose source | PSNR ↑ | SSIM ↑ | LPIPS ↓ |
|---|---|---|---|
| COLMAP | 34.75 | 0.961 | **0.270** |
| vid2sfm | **34.87** | 0.961 | 0.272 |

Each run: 30,000 steps, a million Gaussians, 1.4 GB peak VRAM. One run per row, so the 0.12 dB
difference does not mean vid2sfm is better. Video frames are close together, so every held-out
frame has near neighbours in the training set: these scores are not comparable with the garden
scene below.

### Same images, two pose sources

<p align="center">
  <img src="assets/garden_pose_sources.jpg" alt="A held-out view of the garden scene: the photo, the scene trained on COLMAP's poses, and the scene trained on vid2sfm's poses">
  <br>
  <em>A held-out view of the garden. Left: photo. Middle: trained on COLMAP's poses. Right:
  trained on vid2sfm's poses.</em>
</p>

[Mip-NeRF 360](https://jonbarron.info/mipnerf360/) `garden`, 185 photos at 1297×840. Both runs
train on the same 161 photos with the same settings and are scored on the same 24 held-out ones;
only the poses and the sparse points used for initialization differ:

| Pose source | PSNR ↑ | SSIM ↑ | LPIPS ↓ |
|---|---|---|---|
| COLMAP (shipped with the dataset) | 27.22 | 0.857 | 0.157 |
| vid2sfm (6 min for all 185 poses) | 27.04 | 0.840 | 0.179 |

One run per row, 80 to 84 min of training each with 1.3 GB peak VRAM on a laptop RTX 3050 Ti.

### Pose accuracy

<table>
  <tr>
    <td width="50%"><img src="assets/garden_reconstruction.png" alt="vid2sfm's reconstruction of the garden scene, with its own focal length, and COLMAP's trajectory overlaid"></td>
    <td width="50%"><img src="assets/tum_trajectory.png" alt="vid2sfm's trajectory against ground truth on TUM freiburg1_xyz"></td>
  </tr>
  <tr>
    <td>Garden: vid2sfm's point cloud and cameras from the photos alone, with COLMAP's trajectory
    dashed on top. Its focal length is 0.03% from COLMAP's; camera positions agree within 0.06%
    of the scene radius, orientations within 0.06° (median).</td>
    <td><a href="https://cvg.cit.tum.de/data/datasets/rgbd-dataset">TUM RGB-D</a>
    <code>freiburg1_xyz</code>, colour images only: all 798 frames tracked over 8 m of handheld
    motion, 0.98 cm ATE RMSE against motion-capture ground truth.</td>
  </tr>
</table>

Each stage of vid2sfm cuts the TUM error: 7.26 cm with two-view initialization and PnP tracking
alone, 2.65 cm with the local map, 1.05 cm with local bundle adjustment and 0.98 cm with global
bundle adjustment (ATE RMSE after similarity alignment, measured with
[evo](https://github.com/MichaelGrupp/evo)).

## Running it on your own video

After the setup in both submodules, from this folder:

```bash
python vid2sfm/scripts/extract_frames.py video.mp4 data/myscene --fps 5
python vid2sfm/scripts/run_frames.py data/myscene --images frames --out data/myscene/vid2sfm
python sfm2splat/scripts/train.py data/myscene/vid2sfm --images data/myscene/frames \
    --max-width 720 --out sfm2splat/outputs/myscene
python sfm2splat/scripts/view.py data/myscene/vid2sfm --images data/myscene/frames \
    --run sfm2splat/outputs/myscene
```

The last command opens the trained scene in the browser; with `--site docs` it instead writes a
static site like the [one linked above](https://silvaan09.github.io/Vid2Splat/), ready for
GitHub Pages. `--max-width 720` is what fit the portrait video above into 4 GB of VRAM.

To compare against COLMAP, `vid2sfm/scripts/run_colmap.py data/myscene` writes COLMAP's
reconstruction to `data/myscene/colmap` (COLMAP on the PATH, in `COLMAP_EXE` or at `--colmap`),
and `vid2sfm/scripts/compare_poses.py data/myscene/vid2sfm data/myscene/colmap` reports how far
the two sets of poses are apart.

## Getting the code

```bash
git clone --recurse-submodules https://github.com/Silvaan09/Vid2Splat.git
```

If you cloned without `--recurse-submodules`:

```bash
git submodule update --init
```

Setup instructions are in each submodule's README. Both install into the same Python 3.12
environment; training needs an NVIDIA GPU.

```
vid2splat/
├── vid2sfm/      # submodule: video → poses + sparse points
├── sfm2splat/    # submodule: poses + images → Gaussian splat
├── assets/       # images on this page
├── docs/         # GitHub Pages site: the browser viewer with the kitchen scene
├── data/         # datasets and videos (not committed)
└── tools/        # local tools such as COLMAP (not committed)
```

## Status

- [x] Visual odometry / SfM with a local map and local and global bundle adjustment,
      benchmarked on TUM RGB-D
- [x] Gaussian Splatting training, evaluation, fly-through rendering and a browser viewer
- [x] COLMAP and vid2sfm poses compared on Mip-NeRF 360 `garden`
- [x] A phone video trained end to end on vid2sfm poses
- [x] The same phone video trained on COLMAP's poses, for a direct comparison
- [x] The browser viewer with a demo scene, hosted on GitHub Pages
- [x] Own focal length estimate, so a video goes to a splat without COLMAP
- [ ] Stretch: loop closure, learned features, pose refinement during training
- [ ] Future: geometric and colour editing of the trained Gaussian scenes

## Credits

3D Gaussian Splatting (Kerbl et al., SIGGRAPH 2023), with
[gsplat](https://github.com/nerfstudio-project/gsplat) for rasterization and densification;
[OpenCV](https://opencv.org) and [SciPy](https://scipy.org) for vid2sfm;
[GaussianSplats3D](https://github.com/mkkellogg/GaussianSplats3D) and
[three.js](https://threejs.org) for the browser viewers;
[evo](https://github.com/MichaelGrupp/evo) and
[LPIPS](https://github.com/richzhang/PerceptualSimilarity) for evaluation;
[TUM RGB-D](https://cvg.cit.tum.de/data/datasets/rgbd-dataset) (Sturm et al.) and
[Mip-NeRF 360](https://jonbarron.info/mipnerf360/) (Barron et al.) datasets;
[COLMAP](https://colmap.github.io) as the reference.
