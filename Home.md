Welcome to the jetbot wiki!
This page details how to create the JetBot SD card image from scratch.

This is useful in case you want to distribute a modified version of the JetBot SD card image.

Flash SD card by following [Getting Started with Jetson Nano Developer Kit.](https://developer.nvidia.com/embedded/learn/get-started-jetson-nano-devkit).

Use the username / password jetbot / jetbot
Make sure to log in automatically
Insert SD card into Jetson Nano and power on

```
sudo apt update && sudo apt upgrade -y
```
Enable i2c permissions
```
sudo usermod -aG i2c $USER
```
Install pip and some python dependencies
```
sudo apt-get update
sudo apt install python3-pip python3-pil -y
sudo pip3 install --upgrade numpy 
```
Install the pre-built TensorFlow pip wheel by following these instructions

Install the [pre-built PyTorch pip wheel](https://forums.developer.nvidia.com/t/pytorch-for-jetson-version-1-7-0-now-available/72048) we provide for this project.
```
wget https://nvidia.box.com/shared/static/cs3xn3td6sfgtene6jdvsxlr366m2dhq.whl -O torch-1.7.0-cp36-cp36m-linux_aarch64.whl
sudo apt-get install python3-pip libopenblas-base libopenmpi-dev -y
pip3 install Cython
pip3 install numpy torch-1.7.0-cp36-cp36m-linux_aarch64.whl

```
Torchvision
```
sudo apt-get install libjpeg-dev zlib1g-dev libpython3-dev libavcodec-dev libavformat-dev libswscale-dev -y
git clone https://github.com/pytorch/vision torchvision   # see below for version of torchvision to download
cd torchvision
git checkout tags/v0.8.1
export BUILD_VERSION=0.8.1
python3 setup.py install --user


```

Install traitlets (master, to support the unlink() method)
```
sudo python3 -m pip install git+https://github.com/ipython/traitlets@4.x
```
Install jupyter lab
```
sudo apt install nodejs npm -y
sudo pip3 install jupyter jupyterlab
sudo jupyter labextension install @jupyter-widgets/jupyterlab-manager
sudo jupyter labextension install @jupyterlab/statusbar
jupyter lab --generate-config
jupyter notebook password
```
You should then enter the password jetbot (unless you want to use a custom password).

Install this repo
```
cd
sudo apt install python3-smbus
git clone https://github.com/NVIDIA-AI-IOT/jetbot
cd jetbot
sudo apt-get install cmake
sudo python3 setup.py install
```
Install jetbot services
```
cd jetbot/utils
python3 create_stats_service.py
sudo mv jetbot_stats.service /etc/systemd/system/jetbot_stats.service
sudo systemctl enable jetbot_stats
sudo systemctl start jetbot_stats
python3 create_jupyter_service.py
sudo mv jetbot_jupyter.service /etc/systemd/system/jetbot_jupyter.service
sudo systemctl enable jetbot_jupyter
sudo systemctl start jetbot_jupyter
```
Make swapfile
```
sudo fallocate -l 4G /var/swapfile
sudo chmod 600 /var/swapfile
sudo mkswap /var/swapfile
sudo swapon /var/swapfile
sudo bash -c 'echo "/var/swapfile swap swap defaults 0 0" >> /etc/fstab'
```
Copy JetBot notebooks to home directory
```
cp -r ~/jetbot/notebooks ~/Notebooks
```