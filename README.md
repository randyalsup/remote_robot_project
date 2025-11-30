# remote_robot_project

Monorepo for the remote robot system.

Layout:
- controller/  -- code for the Pi Zero 2W (remote controller)
- robot/       -- code for the Pi 5 (robot runtime). ADS1115 sampler lives here.
- shared/      -- shared modules/utilities
- docs/        -- documentation and setup notes

Quick start (on the robot Pi):

```bash
sudo apt update
sudo apt install -y python3 python3-venv python3-pip i2c-tools
sudo usermod -aG i2c $USER
python3 -m venv ~/venv
source ~/venv/bin/activate
pip install -r robot/requirements.txt
```
