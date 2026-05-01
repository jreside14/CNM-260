# CNM-260 Netdata Docker Project

## Project Overview

For this project, I deployed Netdata on a Raspberry Pi 5 using Docker. Netdata is an open-source monitoring dashboard that shows real-time system information such as CPU usage, memory usage, disk activity, and network traffic.

This project connects to my home lab work because I have been using my Raspberry Pi to learn Linux, networking, Docker, and system monitoring.

## Project Links

- Netdata GitHub: https://github.com/netdata/netdata
- Netdata Docker Hub: https://hub.docker.com/r/netdata/netdata
- Medium Documentation: ADD LINK HERE AFTER PUBLISHING

## Docker Command Used

```bash
docker run -d --name=netdata \
  -p 19999:19999 \
  --cap-add SYS_PTRACE \
  --security-opt apparmor=unconfined \
  netdata/netdata