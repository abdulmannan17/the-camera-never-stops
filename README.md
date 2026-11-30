# The Camera Never Stops — GitHub Pages website

This is a publish-ready website shell for your interactive short film. The player is built; the seven edited video clips can be added later.

## Files and video names

Keep this structure:

```text
the-camera-never-stops/
├── index.html
└── videos/
    ├── opening.mp4
    ├── branchA.mp4
    ├── branchB.mp4
    ├── ending1.mp4
    ├── ending2.mp4
    ├── ending3.mp4
    └── ending4.mp4
```

Use these exact filenames, including capital letters. GitHub Pages hosting is case-sensitive.

## What each clip should contain

1. `opening.mp4` — The Recording: common opening, ending just before the first choice.
2. `branchA.mp4` — Stop Recording: branch A, ending just before the second choice.
3. `branchB.mp4` — Continue Recording: branch B, ending just before the second choice.
4. `ending1.mp4` — The Empty Room.
5. `ending2.mp4` — The Other Recording.
6. `ending3.mp4` — Nobody Is There.
7. `ending4.mp4` — You Finally Noticed.

The player displays the first choice when the opening clip ends, the second choice after the selected branch, and then plays the chosen ending.

## Video export suggestions

- MP4 container, H.264 video, AAC audio.
- 1920×1080 or 1280×720.
- 24 or 30 fps.
- Keep each clip reasonably compressed; large video files can make the site slow.
- Test all clips on a phone and laptop after publishing.

## Important

GitHub Pages is static hosting. It does not store viewer choices or collect analytics by default. The branching happens in the viewer's browser.
