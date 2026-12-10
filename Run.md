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
