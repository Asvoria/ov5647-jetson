gst-launch-1.0 nvarguscamerasrc sensor_id=0 ! 'video/x-raw(memory:NVMM),width=1280,height=720,framerate=30/1,format=NV12' ! nvvidconv flip-method=0 ! nvegltransform ! nveglglessink -e

Downloading the two files on your Windows 10 PC and transferring them to your Jetson Nano keeps everything clean and avoids fighting JetPack 4.x's older browser and SSL certificates.
Follow these steps to download on Windows, transfer to the Jetson Nano, and compile offline:
1. Download Both Files on Your Windows 10 PC
Open your browser on Windows 10 and save both files into your Downloads folder:
 * jetson-inference Repository ZIP:
   * Go to [https://github.com/dusty-nv/jetson-inference](https://github.com/dusty-nv/jetson-inference)
   * Click the green Code button → Download ZIP (saves as jetson-inference-master.zip).
 * Pre-trained SSD-Mobilenet-v2 Model Archive (~65 MB):
   * Go to [https://github.com/dusty-nv/jetson-inference/releases](https://github.com/dusty-nv/jetson-inference/releases)
   * Under the Releases assets (expand Assets if collapsed), click SSD-Mobilenet-v2.tar.gz to download it.
Verification: Both jetson-inference-master.zip and SSD-Mobilenet-v2.tar.gz appear in your Windows Downloads folder.
2. Transfer the Files to Your Jetson Nano
Use whichever transfer method is easiest for you right now:
 * Option A — Over your existing Ethernet or Micro-USB cable (Fastest, no USB stick needed):
   * On Windows, open Command Prompt or PowerShell (Win + R, type cmd, press Enter).
   * Run scp to copy both files directly into your Jetson Nano's home folder (replace your_username with your Jetson login name, and use 192.168.55.1 if connected over Micro-USB or your 192.168.137.x IP if over Ethernet):
     scp %USERPROFILE%\Downloads\jetson-inference-master.zip %USERPROFILE%\Downloads\SSD-Mobilenet-v2.tar.gz your_username@192.168.55.1:~/

   * Type yes if prompted about host authenticity, then enter your Jetson password.
 * Option B — Using a USB Flash Drive:
   * Copy jetson-inference-master.zip and SSD-Mobilenet-v2.tar.gz onto a USB thumb drive on Windows, safely eject it, and plug it into your Jetson Nano.
   * Copy both files from the mounted drive into your home folder (~/).
Verification: On your Jetson Nano terminal, run ls -lh ~/jetson-inference-master.zip ~/SSD-Mobilenet-v2.tar.gz and confirm both files are present with non-zero sizes.
3. Extract and Build Offline on Your Jetson Nano
Run these commands in your Jetson Nano terminal to unpack the pre-trained model into the expected data/networks folder and compile the library without internet access:
cd ~
unzip jetson-inference-master.zip
mv jetson-inference-master jetson-inference
mkdir -p jetson-inference/data/networks
tar -xzvf SSD-Mobilenet-v2.tar.gz -C jetson-inference/data/networks/

cd jetson-inference
mkdir build && cd build
cmake -DENABLE_NVMM=OFF ../

(When the blue CMake model-downloader menu pops up on screen, press Esc or select Cancel so it skips downloading anything online—you already extracted SSD-Mobilenet-v2 manually.)
Now compile and install:
make -j$(nproc)
sudo make install
sudo ldconfig

Verification: Run python3 -c "import jetson.inference, jetson.utils; print('Ready')" and confirm it prints Ready without errors, then run python3 ~/describe_items.py to launch your kid-friendly camera detector.

cd ~/Downloads/jetson-inference
rm -rf utils build
git -c http.sslVerify=false clone https://github.com/dusty-nv/jetson-utils.git utils
mkdir build && cd build
cmake -DENABLE_NVMM=OFF ../
make -j$(nproc) && sudo make install && sudo ldconfig

Now that your Jetson Nano is connected to the internet, you can pull the trt_pose submodule and pre-trained Pose-ResNet18-Body model directly from the terminal without transferring files from Windows.
 * Restore poseNet source files (if you moved them earlier)
   Move poseNet.cpp, poseNet.h, and PyPoseNet back into the jetson-inference source folders:
   cd ~/Downloads/jetson-inference
mv ~/pose_backup/poseNet.* c/ 2>/dev/null || true
mv ~/pose_backup/PyPoseNet.* python/bindings/ 2>/dev/null || true

   Verification: Run ls c/poseNet.cpp and confirm it prints c/poseNet.cpp.
 * Clone the trt_pose submodule into c/pose/trt_pose
   Clone NVIDIA-AI-IOT/trt_pose directly into c/pose/trt_pose so poseNet.cpp finds connect_parts.hpp (using -c http.sslVerify=false to avoid Ubuntu 18.04 SSL certificate issues):
   cd ~/Downloads/jetson-inference
mkdir -p c/pose
rm -rf c/pose/trt_pose
git -c http.sslVerify=false clone https://github.com/NVIDIA-AI-IOT/trt_pose.git c/pose/trt_pose

   Verification: Run find c/pose/trt_pose -name "connect_parts.hpp" and confirm it prints the path to connect_parts.hpp.
 * Download and extract the Pose-ResNet18-Body model
   Download the pre-trained model weights into data/networks/ using wget (or use jetson-inference's built-in download-models.sh tool):
   cd ~/Downloads/jetson-inference/tools
./download-models.sh Pose-ResNet18-Body

   (If download-models.sh hits an SSL error on Ubuntu 18.04, download and extract it manually with wget:)
   cd ~/Downloads/jetson-inference/data/networks
wget --no-check-certificate https://github.com/dusty-nv/jetson-inference/releases/download/v1.0/Pose-ResNet18-Body.tar.gz
tar -xzvf Pose-ResNet18-Body.tar.gz

   Verification: Run ls ~/Downloads/jetson-inference/data/networks/Pose-ResNet18-Body and confirm the .onnx and .json topology files are listed.
 * Compile and install jetson-inference with poseNet enabled
   Re-run CMake and compile the full library:
   cd ~/Downloads/jetson-inference/build
cmake -DENABLE_NVMM=OFF ../
make -j$(nproc)
sudo make install
sudo ldconfig

   (When the blue model-downloader menu pops up during cmake, press Esc or select Cancel.)
   Verification: Run python3 -c "import jetson.inference; net = jetson.inference.poseNet('resnet18-body'); print('PoseNet Ready')" and confirm it prints PoseNet Ready (the first run takes ~1–2 minutes to compile the TensorRT .engine file).

describe_items.py isn't a built-in script inside jetson-inference—it's the custom Python script we wrote earlier, so it only exists if you save it to your home directory (~/describe_items.py).
Create the file now and run it against your SSD-Mobilenet-v2 model and OV5647 camera:
 * Create ~/describe_items.py from your terminal
   Run this single block to write the complete script directly into ~/describe_items.py:
   cat << 'EOF' > ~/describe_items.py
import jetson.inference
import jetson.utils

net = jetson.inference.detectNet("ssd-mobilenet-v2", threshold=0.5)
camera = jetson.utils.videoSource("csi://0")
display = jetson.utils.videoOutput("display://0")

descriptions = {
    "person": "a human friend",
    "cup": "a drinking cup",
    "bottle": "a water bottle",
    "cell phone": "a smartphone",
    "book": "a storybook",
    "teddy bear": "a cuddly teddy bear",
    "cat": "a furry cat",
    "dog": "a friendly dog",
    "banana": "a yellow banana",
    "apple": "a crunchy apple",
    "car": "a toy or real car",
    "chair": "a chair to sit on",
}

last_announced = set()

while display.IsStreaming():
    img = camera.Capture()
    detections = net.Detect(img)

    currently_visible = set()
    for d in detections:
        label = net.GetClassDesc(d.ClassID)
        score = int(d.Confidence * 100)
        currently_visible.add(label)

        if label not in last_announced:
            desc = descriptions.get(label, f"a {label}")
            print(f"I see {desc}! ({score}% sure)")

    last_announced = currently_visible
    display.Render(img)
    display.SetStatus("Offline Object Detector | Hold an item in front of the camera!")
EOF

   Verification: Run ls -la ~/describe_items.py and confirm the file is created (~1.1 KB).
 * Verify your SSD-Mobilenet-v2 model folder is in place
   Confirm the pre-trained model files exist where jetson-inference expects them:
   ls -la /usr/local/bin/networks/SSD-Mobilenet-v2 ~/Downloads/jetson-inference/data/networks/SSD-Mobilenet-v2

   Verification: At least one of those folders lists ssd_mobilenet_v2_coco.uff and ssd_coco_labels.txt. (If neither exists yet, extract SSD-Mobilenet-v2.tar.gz into /usr/local/bin/networks/ with sudo tar -xzvf ~/Downloads/SSD-Mobilenet-v2.tar.gz -C /usr/local/bin/networks/.)
 * Run the object detector
   Launch the script from your Jetson desktop terminal (not over SSH without -X, so display://0 opens on your monitor):
   python3 ~/describe_items.py

   Verification: The first launch takes ~1–2 minutes while TensorRT builds the .engine cache file, then opens the live OV5647 video window and prints I see ...! in the terminal when you hold an object in front of the lens.

sudo sed -i '1i from __future__ import annotations' /usr/lib/python3.6/dist-packages/jetson_utils/types/env.py
grep -rnE "\b(list|dict|tuple|set)\[" /usr/lib/python3.6/dist-packages/jetson_utils/

for f in $(grep -rlE "\b(list|dict|tuple|set)\[" /usr/lib/python3.6/dist-packages/jetson_utils/); do
    sudo sed -i '1i from __future__ import annotations' "$f"
done

sudo find /usr/lib/python3.6/dist-packages/jetson_utils/ -name "*.py" -exec sed -i '/from __future__ import annotations/d' {} +

sudo python3 - << 'EOF'
import glob, re

files = (
    glob.glob("/usr/lib/python3.6/dist-packages/jetson_utils/**/*.py", recursive=True) +
    glob.glob("/usr/lib/python3.6/dist-packages/jetson/**/*.py", recursive=True)
)

pattern = re.compile(r'\b(list|dict|tuple|set)\[')

for path in set(files):
    with open(path, "r") as f:
        content = f.read()
    if pattern.search(content):
        new_content = pattern.sub(lambda m: m.group(1).capitalize() + "[", content)
        new_content = "from typing import List, Dict, Tuple, Set\n" + new_content
        with open(path, "w") as f:
            f.write(new_content)
        print("Patched:", path)
EOF
