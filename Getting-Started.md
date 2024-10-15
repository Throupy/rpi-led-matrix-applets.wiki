This guide will help you set up and run the project on your Raspberry Pi.


## Prerequisites
- Raspberry Pi with Raspbian OS
- 64x64 LED matrix
- Python 3.x
- Required Python packages (see requirements.txt)

## Installation
1. Clone the repository:
```bash
git clone https://github.com/Throupy/rpi-led-matrix-applets.git
cd rpi-led-matrix-applets
```

2. Install the required packages:
```bash
sudo python3 -m pip install -r requirements.txt
```

## Running the Application
1. Ensure you are running the script as root:
```bash
sudo python3 app.py
```

2. Use the Xbox controller or keyboard to navigate the menu and select applets.