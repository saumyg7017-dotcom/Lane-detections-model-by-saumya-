# Lane Detection and Lane-Centering Offset

A computer vision project that detects the left and right lane boundaries in road video, overlays them on every frame, and shows how far the vehicle is from the centre of the lane, in pixels.

**Run it in Google Colab:** [Open the notebook](https://colab.research.google.com/drive/1bKmnnnnKcYBEP1-g-1LLKEJPGqKsFAVe?usp=sharing)
# demo video
https://github.com/user-attachments/assets/fb8090bc-20cf-429f-bfed-7bf5d55e9711 



## Output

For each frame of the input video, the system produces:

- **Green lines** over the detected left and right lane boundaries
- **A live offset reading** in the top-left corner, for example `Centered offset=-16px`

A negative offset means the vehicle is left of the lane centre. A positive offset means it is right of the centre. A value close to 0 means the vehicle is well centred.

## Features

- Detects left and right lane boundaries on every video frame
- Draws the detected lanes over the original footage
- Calculates the vehicle's lateral offset from the lane centre in pixels, frame by frame
- Produces an output signal that can feed a lane-keeping controller

## How to use

1. Open the Colab notebook using the link above.
2. Upload your road video.
3. Run all cells (Runtime, then Run all).
4. View or download the processed video with the lane overlay and offset reading.

## Applications

- Lane-keeping assistance for autonomous vehicles and robots
- Driver-assistance research and prototyping
- Learning project for computer vision and perception

## Future improvements

- Convert pixel offset to real-world distance using camera calibration
- Handle curved lanes, shadows and faded markings
- Output a steering command from the offset, for use on a robot or in ROS

## Author

**Saumya Gupta**, B.Tech Computer Science (IoT and Intelligent Systems), Manipal University Jaipur
[LinkedIn](https://linkedin.com/in/saumya-gupta-a8934b299) | [GitHub](https://github.com/saumyg7017-dotcom)
