This page lists all the materials I needed to set up this project:

## For the playmat
Since I wasn't able to get the official vinyl at the start of the project, I first used a cutting mat to represent a miniature environment of the playmat (30x20cm).

## For the ArUcos tags:
I used an [online tag generator](https://chev.me/arucogen/) to generate the various tags I needed:
* Dictionary: 4x4
* IDs: From 20 to 23 (for the table); and from 1 to 10 (for the robot tag) 
* Size : 20 mm (2 cm). you can change the sizes to fit the dimensions of your scene.


## For camera calibration:
I download a calibration chessboard from an [online generator](https://markhedleyjones.com/projects/calibration-checkerboard-collection) with parameters: A4 - 25mm squares - 10x7 verticies, 11x8 squares.

The chessboard I use for calibration is also available in PDF format in the [docs/](https://github.com/Mowibox/aruco-map-locator/blob/main/docs/calibration_chessboard.pdf) folder.


## For the calculation unit:
* PC: The project should run on any fairly recent PC
* OS: [Ubuntu 24.04](https://ubuntu.com/download/desktop)
* Programming language: [Python](https://www.python.org/downloads/) 3.12.3
* Middleware: [ROS2 Jazzy Jalisco](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html)
* Simulation software: [Unity](https://unity.com/download) (Only for the [simulation](https://github.com/Mowibox/aruco-map-locator/wiki/5-%E2%80%90-Simulation-with-Unity) part)

## For capturing the video stream
* [A Raspberry Pi 4B with 4GB RAM](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/)
* A 16GB SD card with Ubuntu 22.04 OS
* [A CAM-OV5647 camera](https://github.com/INNO-MAKER/CAM-OV5647/blob/main/CAM-OV5647%20UserManual%20V2.md)

> [!NOTE]
> The Raspberry Pi can also be replaced by a USB camera directly connected to the computing unit (PC).
In this configuration, the entire project (video capture, ArUco detection, and pose estimation) can run solely on the computing unit without requiring a Raspberry Pi.

## Packages requirements

Install the necessary packages using the `requirements.txt` file tailored to your use case:

* If you are using a Raspberry Pi without GUI (screen), use:

```bash
pip install .[headless]
```

* On your computer (your GUI calculation unit), use:

```bash
pip install .[gui]
```

* For development tools, use:

```bash
pip install .[dev]
```