# Rishabh Namdev: portfolio

Personal portfolio site, live at **https://rishabh-namdev.github.io/portfolio/**

AI/ML systems integration engineer working on AI vision for industrial robots, perception for drones and mobile robots, and embedded AI.

## What's on the site

- **About** and **Journey:** Apera AI, University of Michigan-Dearborn research, education, Indore Innovation Hub and Dtown Robotics
- **Projects** (each opens a detail window with figures, demo videos and code links):
  visually impaired navigation assistance,
  [off-road semantic segmentation](https://github.com/Rishabh-Namdev/Semantic-Segmentation--for-Off-Road-Vehicles),
  [human pose estimation](https://github.com/Rishabh-Namdev/Human_Pose_Estimation_Using_Deep_learning),
  [warehouse obstacle-avoiding robot](https://github.com/Rishabh-Namdev/Adaptive-Robotic-System-for-Warehouse-Floor-Obstacle-Identification),
  Double Tree RRT* path planning, and
  [employee activity monitoring](https://github.com/Rishabh-Namdev/Employee-monitoring-system)
- **Research paper** (AIP, flapping-wing robot), **Team Xenon**, **technical skills** and **contact**

## How it's built

A static page (`index.html`) built on the [Start Bootstrap Agency](https://github.com/StartBootstrap/startbootstrap-agency) template (Bootstrap 4, jQuery, Font Awesome). There's no build step: GitHub Pages publishes the `main` branch as is.

To preview locally:

```bash
python -m http.server 8000
# open http://localhost:8000
```

## Editing

- **Text:** edit `index.html`. Each section is marked with a comment (`About Me Section`, `Journey Section`, `Portfolio Grid`, ...).
- **New project:** copy one `portfolio-item` card in the Portfolio Grid and one `portfolio-modal` block, and give both the same id.
- **Images:** put them under `img/` or `experience/` and reference them with forward slashes (`img/portfolio/...`). Backslash paths only work on Windows.
- Keep large GIFs and videos out of the page. Upload them to YouTube and embed them instead.

## License

The template is © Start Bootstrap (Blackrock Digital LLC), released under the [MIT License](LICENSE).
