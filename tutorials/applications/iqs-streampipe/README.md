<!--
 Copyright (c) 2025 Innodisk Corp.
 
 This software is released under the MIT License.
 https://opensource.org/licenses/MIT
-->

# iQS-Streampipe
Streampipe is a C++ GStreamer and OpenCV-based multi-stream video processing pipeline. It supports real-time video input from UVC cameras or video files, and displays composite video output using a GStreamer compositor.

The set IDs are ordered on the screen from left to right, then from top to bottom
> Note: The demo GIF may take some time to load. If it does not appear immediately, please wait.

<div align="center"><img width="80%" src="./fig/image0.png"></div>

<div align="center"><img width="80%" src="./fig/gif0.gif"></div>

# How to Deploy

## Supported Versions

Choose the iQ-Studio version that matches your platform. To check your BSP version, run `cat /etc/innodisk/BSP-version` on the platform.

| Your platform | iQ-Studio version |
| :--- | :--- |
| BSP v2.5.0 or later | `v0.0.12` or later |
| BSP earlier than v2.5.0 | `v0.0.10` |
| Ubuntu image `x09` | `v0.0.10` |

For `v0.0.10`, run `git checkout v0.0.10` in the `iQ-Studio` directory before `./install.sh`. To return to the latest version, run `git checkout main`.

## What You Need?

1. At least 10 GB of free disk space
2. A monitor

## How to Start?
    
```bash
git clone https://github.com/InnoIPA/iQ-Studio.git
cd iQ-Studio
./install.sh
```

# How to Use
1. Use iqs-launcher and autotag tools to automatically pull or build a compatible docker image.
    
    ```bash
    iqs-launcher --autotag iqs-streampipe
    ```
    
2. You will see it on the screen.
    > Note: The demo GIF may take some time to load. If it does not appear immediately, please wait.
    
    ![iQS-Streampipe showing nine video channels with person detection and FPS overlay](./fig/gif1.gif)

# How to Change the Custom Model and Video Source

For advanced features and usage examples, see the [iqs-streampipe SDK guide](../../sdks/iqs-streampipe/README.md) to learn more.

# Known Issue
The current Qualcomm codec driver may, under certain conditions, cause the system to restart unexpectedly. If this occurs, re-run the process to continue.
