In this type of perspective problem, it is important to calibrate the camera to avoid distortions that would distort the values observed with the camera.

**Please note: When adjusting your camera's focus, do not touch it again after calibration.**

## Packages requirements

Install the necessary packages using the `requirements.txt` file tailored to your use case:

* If you are using a Raspberry Pi without GUI (screen), use the `requirements-headless.txt` file 
```bash
pip install -r requirements-headless.txt
```

* On your computer, use the `requirements-gui.txt` file 
```bash
pip install -r requirements-gui.txt
```

## Adjusting parameters

The [camera_calibration.py](https://github.com/Mowibox/aruco-map-locator/blob/main/camera_calibration.py) file can be found at the root of the repository.

Modify the first lines of the codes with your own parameters:

```python
CHESSBOARD_SIZE = (7, 10) # Number of inners corners (row, col)
SQUARE_SIZE = 0.025       # In meters (25 mm)
N_IMAGES = 0              # Counter for the number of chessboard detections (NOTHING TO CHANGE HERE!)
TIME_DELAY = 3            # Minimal time between two detections (You can change it if you need to)

# Frame dimensions
FRAME_WIDTH = 320
FRAME_HEIGHT = 240
```

_Note: Note that the frame size you use for calibration must later be consistent with your video stream display size. I used a small frame size (320x240) to improve performance and reduce latency. If you're using more powerful hardware than a Raspberry 4, feel free to increase the size!_

## How to use the code

Run the code with the following line:
```bash 
python3 camera_calibration.py 
```

Running the code opens a web page with the camera video stream at: http://XXX.XXX.XXX.XXX:5000 with XXX.XXX.XXX.XXX the IP address of my Raspberry Pi. As I'm using it headless, I open this page with my laptop.


<p align="center">
  <img src="https://github.com/user-attachments/assets/62b87213-a50a-4454-a44d-2fdfd193cd5e" alt="Camera calibration">
  <br>
</p>

When the chessboard grid is detected in the image, you can see the different lines of the detection and the counter goes up. `TIME_DELAY` allows you to set the delay between two captures (default is 3s).  Once the total number of images has been reached, the program calculates the calibration parameters and saves them in a yaml file inside the ros2_ws folder (ros2_ws/src/image_provider/config/cam_params.yaml).

`cam_params.yaml`:
```yaml
camera_matrix:
- - 286.92089496386194
  - 0.0
  - 151.384984212088
- - 0.0
  - 287.38247977558444
  - 108.86793074284887
- - 0.0
  - 0.0
  - 1.0
distortion_coefficients:
- - -0.43689998889085596
  - 0.2657031618761333
  - -0.0018420582737331732
  - 4.71441821443245e-06
  - -0.09939492129748535
```
## Changing the maximal number of captured images

You can also run the program with the `--max_img` argument, which allows you define the maximum number of images to be captured. For example, with 30 images you can write:

```bash 
python3 camera_calibration.py --max_img 30
```