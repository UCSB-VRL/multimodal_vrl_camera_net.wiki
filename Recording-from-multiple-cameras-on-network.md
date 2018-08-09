# Initialization
To record with multiple cameras, set the correct host IP in `client.py`, `cam1.py` and `camN.py`. `server_threads.py` is used to create the synchronization server for the sets of cameras. `cam1.py` is ran on the computer controlling the master camera (same as server_threads). `camN.py` is ran on the slave cameras. Frames are recorded when each camera sends a ready signal. Each camera outputs a text file to synchronize frames with the other cameras. Lab RPis are set up to use the vrl-decu network with static IPs (little white TP-LINK router

# Control Recording
After the systems are initalized you can control recording from