# Rishabh Namdev: portfolio

Personal portfolio site, live at **https://rishabh-namdev.github.io/portfolio/**

AI/ML systems integration engineer working on AI vision for industrial robots, perception for drones and mobile robots, and embedded AI.

## What's on the site

- **Experience:** Apera AI, University of Michigan-Dearborn research, Indore Innovation Hub, Dtown Robotics, and education
- **Projects** (with demo videos and code):
  [warehouse obstacle-avoiding robot](https://github.com/Rishabh-Namdev/Adaptive-Robotic-System-for-Warehouse-Floor-Obstacle-Identification),
  [off-road semantic segmentation](https://github.com/Rishabh-Namdev/Semantic-Segmentation--for-Off-Road-Vehicles),
  [employee activity monitoring](https://github.com/Rishabh-Namdev/Employee-monitoring-system),
  [human pose estimation](https://github.com/Rishabh-Namdev/Human_Pose_Estimation_Using_Deep_learning),
  visually impaired navigation assistance, and Double Tree RRT* path planning
- **Research and competitions:** the AIP-published flapping-wing robot paper and Team Xenon
- **Skills** and **contact**

## How it's built

A single static page, `index.html`, with plain HTML, CSS and a few lines of JavaScript. There's no build step and no framework. Demo videos are YouTube embeds that load only when clicked, so the page stays fast.

To preview locally:

```bash
python -m http.server 8000
# open http://localhost:8000
```

GitHub Pages publishes the `main` branch automatically.

## Editing

- **Text:** edit `index.html`. Each section is marked with a comment (`HERO`, `EXPERIENCE`, `PROJECTS`, ...).
- **New project:** copy one `<article class="project">` block. For the video, set `data-yt` to the YouTube video ID.
- **Images:** add them under `img/` or `experience/` and reference them with forward slashes. Encode spaces as `%20`.

The `css/`, `js/`, `scss/`, `vendor/` and `mail/` folders belong to the previous Start Bootstrap "Agency" template and are no longer used by the page.
