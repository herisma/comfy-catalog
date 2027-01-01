# Blood previs template

Shot-table-driven previs renderer in Blood. Edit the shot table, render,
check camera work / lens / edit length before spending generation credits.
See `../docs/previs-guide.md` for the directing rules behind the defaults.

The previs is built to be handed straight to a video model, not just
watched: grey set, saturated color-ID characters/props, articulated
figures (tapered limbs, elbow/knee joints, hand/foot blocks — thick
segments, not thin cylinders, which models misread as props), plus
matching depth and pose-skeleton passes and first/last frames.

## Render

```sh
blood build -o previs

# color pass (slate overlay: shot no, lens/FOV, timecode, thirds guides)
./previs color | ffmpeg -y -f rawvideo -pix_fmt rgb24 -s 960x540 -r 24 -i - \
    -c:v libx264 -pix_fmt yuv420p -crf 23 previs.mp4

# depth pass (grayscale, near bright / far dark, NO overlay)
./previs depth | ffmpeg -y -f rawvideo -pix_fmt rgb24 -s 960x540 -r 24 -i - \
    -c:v libx264 -pix_fmt yuv420p -crf 23 previs_depth.mp4

# pose pass (joint skeleton dots/lines on black, NO overlay)
./previs pose | ffmpeg -y -f rawvideo -pix_fmt rgb24 -s 960x540 -r 24 -i - \
    -c:v libx264 -pix_fmt yuv420p -crf 23 previs_pose.mp4

# first/last frame per shot, color + depth + pose (PPM; ffmpeg -i x.ppm x.png)
./previs frames   # -> frames/shotN_{first,last}_{color,depth,pose}.ppm
```

Partial render / stills: `./previs [color|depth|pose] [frame_count] [start_frame]`
(e.g. `./previs color 1 36` = frame at 1.5s). Bare `./previs 240 0` still
works as color.

Depth mapping is fixed-range, not per-shot normalized, so brightness is
comparable across shots: `DEPTH_NEAR = 0.5m` (white) to `DEPTH_FAR = 30m`
(black), gamma 0.7, sky black. Change the constants in `main.blood` if
your set scale differs.

## Color-ID convention

The set (buildings, ground, lamps, railing) stays grey. Each character
and key prop gets ONE saturated flat color — the video model reads
color = identity ("the red figure is the protagonist"). Example:
subject red, second character blue, key props (sign board, crate) yellow.
Characters are rounded mannequins: tapered capsule upper/lower arms and
legs with sphere elbow/knee/shoulder joints, sphere hands, ellipsoid feet,
ball head with flattened white face + nose ball showing facing. The set
(buildings, crate) stays boxy — buildings are boxes. Segments stay thick (~0.13-0.19m) — thin cylinders get
misread as pens/weapons and cause artifacts. `chibi: 1` switches to
big-head short-body proportions; previs proportions MUST match the final
character or the generated silhouette drifts. The ground is plain grey,
no checker pattern (models copy it literally).

## Edit the shot table

In `main.blood`, `shot_table()` is the only part to change. Per shot:

| field | meaning |
|---|---|
| `duration_secs` | edit length of the shot |
| `lens_mm` | full-frame lens; FOV = 2*atan(18/mm). 16 gag / 24 wide / 35 daily / 50 natural / 85 close |
| `cam_start`, `cam_end` | camera position keyframes, smoothstep between |
| `look_start`, `look_end` | look-at targets; offset from subject for rule-of-thirds |
| `subject`, `subject_end` | root position keyframes (path), meters; action adds jump height / lunge |
| `subject_color` | saturated color ID |
| `facing_start`, `facing_end` | 0 = facing +Z (camera side), 90 = facing +X; interpolated (turns) |
| `action` | pose-library timeline code, see below |
| `chibi` | 1 = big-head short-body proportions, 0 = normal |

Action codes (anticipation / overshoot / easing built in, root motion
included): 0 idle, 1 walk cycle, 2 run cycle, 3 jump punch
(crouch -> air -> land absorb), 4 punch, 5 kick, 6 fall/trip sprawl,
7 point, 8 arms crossed, 9 turn hop, 10 reaction recoil.
| `caption` | slate text, UPPERCASE A-Z 0-9 and `: / . - + ( )` |

Units are meters, +X right, +Y up, +Z toward the camera side.
The example set (grey buildings with window grids/doors, sign board,
streetlamps, railing, foreground pillar, blue second character) lives in
`draw_scene()` — replace pieces there to block out your own set.

`example.mp4` / `example_depth.mp4` / `example_pose.mp4` are the shipped
4-shot action example: 24mm chibi run-in dolly, 50mm jump punch, 85mm
reaction close, 16mm gag fall wide — 10s, 960x540, 24fps.

## Handing the previs to generation

**Route A — Ref2VA reference video (simplest).** Feed the color previs
as the reference video, character sheet(s) as reference images, and say
what the previs is for:

> <Video 1> is a grey clay previz: copy ONLY its motion, blocking and
> camera. Preserve character positions, trajectories, camera movement
> and shot timing.

Name each color ID in the prompt ("the red figure is <Picture 1>").
Previs speed = final speed; a slow previs makes a slow film.

**Route B — depth + pose ControlNet (strongest lock; the only route that
actually forces composition).** Reference video alone does NOT force
blocking — it is a soft hint and the model re-composes. Feed
`previs_depth.mp4` and `previs_pose.mp4` to the MiniMax H3 Fun
ControlNet Union 2.0 in ComfyUI as two chained controls: **depth
strength 0.3 + pose strength 0.7** (strengths sum across the chain —
1.0 + 1.0 saturates), `end_percent` ~0.6 so late steps can add texture.
Pose is what holds the figure's size/position; depth alone drifts in
distance. Control videos must match the generation's length, width and
height exactly. Keep character references for identity. Generate
per-shot and pin first/last frames (FL2VA) for camera moves. Details:
`../docs/previs-guide.md` section 6.

First/last frames from `./previs frames` double as FL2VA keyframes or
storyboard stills for approval before generating.
