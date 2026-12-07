# Pet Cam

An AI camera that keeps an eye on Puka and Tofu. *August 2026 – present*

> The source code for this project is private. This repo is the write-up. See it on my site: **[ashwinjain.me/projects/pet-cam](https://ashwinjain.me/projects/pet-cam)**, and the demo on [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7525601384680013824/).

## Why I built it

Stock object detectors learn from the COCO dataset, which has a cat class and **no rabbit**. Point one at our room and it sees Puka and is blind to Tofu. Fixing that became the heart of the project.

We built it for our three-person household to use every day: a **native iPhone app that pings us** when the pets do something worth seeing, with the clip, plus a live view that **switches itself off whenever someone might be home**.

## What I learned

- Testing **off-the-shelf YOLO models** on live footage first, then **hand-triaging 2,000+ frames in CVAT** to see exactly where they failed
- A **data pipeline** (sampling, dedup, labeling, splits, evaluation) to train a **custom PyTorch cat and bunny detector on AWS GPUs**, comparing versions on held-out clips before promoting one
- An **in-app labeling loop** that sends low-confidence frames to the household (with streaks and a leaderboard); retraining on their answers raised precision from **92% to 97%** and **halved repeat false alarms**
- Streaming an **RTSP IP camera through MediaMTX** to a **native SwiftUI iOS app**, with push alerts and per-person rules (zoomies included)
- **Privacy as a control, not a setting**: remote access over **Tailscale keeps the live stream off the public internet**, and a person-gate cuts it whenever someone might be home

## Stack

YOLO · PyTorch · CVAT · RTSP · MediaMTX · MongoDB · Tailscale · SwiftUI
