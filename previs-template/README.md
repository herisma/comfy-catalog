# Blood previs template

Shot-table-driven previs renderer in Blood. Edit the shot table, render,
check camera work / lens / edit length before spending generation credits.
See `../docs/previs-guide.md` for the directing rules behind the defaults.

## Render

```sh
blood build -o previs
./previs | ffmpeg -y -f rawvideo -pix_fmt rgb24 -s 960x540 -r 24 -i - \
    -c:v libx264 -pix_fmt yuv420p -crf 23 previs.mp4
```

Partial render / stills: `./previs [frame_count] [start_frame]`
(e.g. `./previs 1 36` = frame at 1.5s).

## Edit the shot table

In `main.blood`, `shot_table()` is the only part to change. Per shot:

| field | meaning |
|---|---|
| `duration_secs` | edit length of the shot |
| `lens_mm` | full-frame lens; FOV = 2*atan(18/mm). 16 gag / 24 wide / 35 daily / 50 natural / 85 close |
| `cam_start`, `cam_end` | camera position keyframes, smoothstep between |
| `look_start`, `look_end` | look-at targets; offset from subject for rule-of-thirds |
| `subject`, `subject_color` | subject feet position (meters) and body color |
| `caption` | slate text, UPPERCASE A-Z 0-9 and `: / . - + ( )` |

Units are meters, +X right, +Y up, +Z toward the camera side.
The example scene (checker ground, background boxes, foreground pillar,
second figure) lives in `draw_scene()` — replace boxes/figures there to
block out your own set. Overlay burns in shot number, caption, lens/FOV,
timecode, and rule-of-thirds guides.

`example.mp4` is the shipped 4-shot example: 24mm dolly-in, 50mm OTS
static, 85mm close dolly, 16mm gag wide — 10s, 960x540, 24fps.
