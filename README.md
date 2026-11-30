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

## Publish with GitHub Pages

1. Sign in to GitHub and create a new **public** repository named `the-camera-never-stops`.
2. Upload `index.html`, the `videos` folder, and this README.
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch `main` and folder `/ (root)`, then save.
6. Wait for GitHub Pages to publish. Your URL will look like:
   `https://YOUR-USERNAME.github.io/the-camera-never-stops/`

You can publish the website before your videos are ready. Until the clips are added, the player will show a clear missing-video message and let you continue through the choice flow to test the branching.

## Add your edited videos later

Upload the seven MP4 files into the `videos` folder using the exact names above. Commit the changes. GitHub Pages will update the site automatically.

## Video export suggestions

- MP4 container, H.264 video, AAC audio.
- 1920×1080 or 1280×720.
- 24 or 30 fps.
- Keep each clip reasonably compressed; large video files can make the site slow.
- Test all clips on a phone and laptop after publishing.

## Important

GitHub Pages is static hosting. It does not store viewer choices or collect analytics by default. The branching happens in the viewer's browser.
