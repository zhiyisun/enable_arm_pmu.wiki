# Quickstart Guide

Paste the following commands into your terminal:
```
sudo apt update
sudo apt install git
git clone https://github.com/zhiyisun/enable_arm_pmu.git
cd enable_arm_pmu/
sudo apt install linux-headers-`uname -r` build-essential bison linux-headers-$(uname -r) flex
make
make runtests
```