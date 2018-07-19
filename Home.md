# Welcome to the multimodal_vrl_camera_net wiki!
### All programs must have root access for usb access to work correctly.
#### If you are having issues detecting primesence camera, run `resetusb.sh`, unplug the camera, then plug it back in.

`prime_seek.py` is for recording RGB|d|t data on one set of cameras.

To record with multiple cameras, set the correct host IP in `client.py`, `cam1.py` and `camN.py`. `server_threads.py` is used to create the synchronization server for the sets of cameras. `cam1.py` is ran on the computer controlloing the master camera. `camN.py` is ran on the slave cameras. Frames are recorded when each camera sends a ready signal. Each camera outputs a text file to synchronize frames with the other cameras. Press s to start recording.

HOG human detection inference is in `features.py`.

In order to generate homographies, use `get_homographies.py` and a board with 4x4 cut out circles. Use a hair dryer to warm the circles for the thermal camera to pick up. Select the 4x4 circles then make adjustments until the grid detector can detect the circles and press s to continue. There will be 5 sets of homographies collected for different planar distances.