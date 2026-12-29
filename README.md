# SiteGuard

**On-premises AI face recognition and access monitoring, built at IT Source.**

SiteGuard connects to a building's existing security cameras, recognizes registered people, checks whether each person is allowed in that area at that time, and alerts security guards within seconds when something needs attention.

> This is a showcase page. SiteGuard is a commercial product, so its source code is private. This page is shared with permission from IT Source.

## The problem

Guards cannot recognize hundreds of faces or remember which department may enter which room. Incidents are often noticed only afterwards, by searching through hours of recordings.

SiteGuard checks every visible face against the site's access rules as people arrive. When it is not sure who someone is, it asks a guard to check instead of guessing a name.

## Status

- Taken from first prototype through a client trial to a sale with a large enterprise client
- Processes over 1,000 access events per day at the client's site
- 164 backend tests and 40 dashboard tests (December 2026)

## My role

I lead the developer team and built most of the system:

- The first working version, end to end: backend, recognition pipeline, access rules, alerts and dashboard
- Live camera processing and its performance work
- Signed updates with rollback, offline licensing, nightly backups and security hardening
- Client requirements, presentations, installation, training and support

My teammate's work includes the dashboard redesign, the CI/CD pipeline and per-device certificates.

## What it does

- **Live monitoring** of IP cameras and USB webcams, plus analysis of recorded video
- **Four clear outcomes:** authorized, unauthorized, unknown, or needs checking
- **Access rules** by department, area and weekly schedule, with exceptions for individuals
- **Alerts with evidence:** a face close-up, the full camera picture and a short video clip
- **Reports** by day, area and department, with CSV export
- **Fully offline:** it runs on one computer at the client's site, with no cloud service

![Access policy page showing which departments may enter which areas, using demo data](images/access-policy.jpg)

*Access policy page, shown with demo data.*

## Architecture

```mermaid
flowchart LR
    CAM[IP cameras] -->|RTSP| READ[Video reader<br/>keeps the newest frame]

    subgraph BOX[One computer at the client's site]
        READ --> DET[Face detection<br/>YuNet]
        DET --> REC[Face recognition<br/>SFace]
        REC --> DEC[Decision over<br/>several frames]
        DEC --> RULES[Access rules engine]
        DEC -->|not sure or unknown| EVT[Events and alerts]
        RULES --> EVT
        EVT --> DB[(PostgreSQL)]
        EVT --> API[FastAPI]
    end

    API --> UI[React dashboard<br/>for guards and administrators]
```

## Engineering challenges

### Keeping up with live cameras

**Problem:** face detection was slower than the camera. Frames queued up, the picture fell behind real time, and the camera dropped the connection.

**Solution:** I separated reading, recognition, live preview and clip recording into their own threads. Recognition always takes the newest frame, so a slow computer skips frames instead of falling behind.

**Result:** on a CPU-only laptop, one camera went from 5–14 frames per second to its full 25. On another, dropped connections went from 4 in 90 seconds to none in a 2-minute test.

### Avoiding wrong names

**Problem:** the recognition model's standard threshold gave a wrong name in early testing.

**Solution:** I recalibrated the thresholds and required several frames to agree before a name is shown. Uncertain cases go to a guard.

**Result:** no wrong names on a small public test set of 11 people. Accuracy depends on each site's cameras, so thresholds are checked again at every installation.

### Updating a system with no internet

**Problem:** the product runs offline on hardware at the client's site, so updates must be safe to install there.

**Solution:** every release is digitally signed. The updater verifies the signature, backs up the data, installs the new version and checks that it is healthy.

**Result:** in testing, a deliberately broken update was rolled back automatically and the data was restored.

## Privacy

- Face data is encrypted and stays on the client's site
- Face data can be deleted for each person on request
- Access is based on roles, and important actions are recorded in an audit log
- Recordings and events are deleted automatically after a set period

## Technology

| Area | Tools |
|---|---|
| Backend | Python, FastAPI, SQLAlchemy, Alembic |
| Computer vision | OpenCV, YuNet, SFace, NumPy |
| Database | PostgreSQL |
| Dashboard | React, TypeScript, Vite |
| Deployment | Docker Compose, nginx, GitHub Actions |
| Testing | pytest, Vitest, axe-core |

## Contact

**Ali Ahmed Shawky**, Software Engineer
[GitHub](https://github.com/AliShawky2005) · [LinkedIn](https://www.linkedin.com/in/ali-ahmed-shawky-62482827b/)

---

© 2026 IT Source. All rights reserved. No license is granted to use, copy or distribute SiteGuard or the material on this page.
