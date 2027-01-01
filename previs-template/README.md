# Blood previs template

Shot-table-driven previs renderer in Blood. Edit the shot table, render,
check camera work / lens / edit length before spending generation credits.
See `../docs/previs-guide.md` for the directing rules behind the defaults.

The previs is built to be handed straight to a video model, not just
watched: grey set, saturated color-ID characters/props, jointed blockout
figures, plus a matching depth pass and first/last frames.

## Render

```sh
blood build -o previs

# color pass (slate overlay: shot no, lens/FOV, timecode, thirds guides)
./previs color | ffmpeg -y -f rawvideo -pix_fmt rgb24 -s 960x540 -r 24 -i - \
    -c:v libx264 -pix_fmt yuv420p -crf 23 previs.mp4

# depth pass (grayscale, near bright / far dark, NO overlay)
./previs depth | ffmpeg -y -f rawvideo -pix_fmt rgb24 -s 960x540 -r 24 -i - \
    -c:v libx264 -pix_fmt yuv420p -crf 23 previs_depth.mp4

# first/last frame per shot, color + depth (PPM; convert with ffmpeg -i x.ppm x.png)
./previs frames   # -> frames/shotN_{first,last}_{color,depth}.ppm
```

Partial render / stills: `./previs [color|depth] [frame_count] [start_frame]`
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
Characters are jointed blockouts (head / torso / shoulder blocks / hips /
legs) with a white face panel + nose wedge showing facing. Shoulder
blocks, not thin arms: thin cylinders get misread as pens/weapons and
cause artifacts. Let the model grow the arms.

## Edit the shot table

In `main.blood`, `shot_table()` is the only part to change. Per shot:

| field | meaning |
|---|---|
| `duration_secs` | edit length of the shot |
| `lens_mm` | full-frame lens; FOV = 2*atan(18/mm). 16 gag / 24 wide / 35 daily / 50 natural / 85 close |
| `cam_start`, `cam_end` | camera position keyframes, smoothstep between |
| `look_start`, `look_end` | look-at targets; offset from subject for rule-of-thirds |
| `subject`, `subject_end` | feet position keyframes (walk path), meters |
| `subject_color` | saturated color ID |
| `facing_deg` | 0 = facing +Z (camera side), 90 = facing +X |
| `pose_start`, `pose_end` | 0 stand / 1 walk / 2 raise right arm / 3 both arms fwd / 4 crouch; interpolated |
| `caption` | slate text, UPPERCASE A-Z 0-9 and `: / . - + ( )` |

Units are meters, +X right, +Y up, +Z toward the camera side.
The example set (grey buildings with window grids/doors, sign board,
streetlamps, railing, foreground pillar, blue second character) lives in
`draw_scene()` — replace pieces there to block out your own set.

`example.mp4` / `example_depth.mp4` are the shipped 4-shot example:
24mm walk-in dolly, 50mm OTS dialogue (arm raise), 85mm close dolly,
16mm gag wide (crouch to arm raise) — 10s, 960x540, 24fps.

## Handing the previs to generation

**Route A — Ref2VA reference video (simplest).** Feed the color previs
as the reference video, character sheet(s) as reference images, and say
what the previs is for:

> <Video 1> is a grey clay previz: copy ONLY its motion, blocking and
> camera. Preserve character positions, trajectories, camera movement
> and shot timing.

Name each color ID in the prompt ("the red figure is <Picture 1>").
Previs speed = final speed; a slow previs makes a slow film.

**Route B — depth + ControlNet (stronger geometry lock).** Feed
`previs_depth.mp4` to the MiniMax H3 Fun ControlNet Union 2.0 (depth
mode) in ComfyUI, strength 0.8 over schedule 0–0.7, then an upscale
pass without the ControlNet. Depth controls shape/camera, not faces or
identity — keep character references for that.

First/last frames from `./previs frames` double as FL2VA keyframes or
storyboard stills for approval before generating.
