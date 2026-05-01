# CNM-260 Netdata Docker Project

## Project Overview

For this project, I deployed Netdata on a Raspberry Pi 5 using Docker to create a lightweight, real-time system monitoring solution. Netdata is an open-source monitoring dashboard that displays system information such as CPU usage, memory usage, disk activity, and network traffic.

This project connects to my home lab work because I have been using my Raspberry Pi to learn Linux, networking, Docker, and system monitoring. Docker was used to simplify deployment by running Netdata in a container, eliminating the need for manual configuration and dependency management.

---

## Project Links

- Netdata GitHub: https://github.com/netdata/netdata  
- Netdata Docker Hub: https://hub.docker.com/r/netdata/netdata  
- Medium Documentation: https://medium.com/p/b43bd6da2967?postPublishedType=initial  

---

## Docker Command Used

```bash
docker run -d --name=netdata \
  -p 19999:19999 \
  --cap-add SYS_PTRACE \
  --security-opt apparmor=unconfined \
  netdata/netdata
```

---

## Verifying the Container

To confirm that Netdata is running, use:

```bash
docker ps
```

You should see a container named `netdata` running.

---

## Accessing Netdata

After running the container, open a web browser and navigate to:

```
http://<your-raspberry-pi-ip>:19999
```

This will bring up the Netdata dashboard displaying real-time system metrics.

---

## Screenshots

- Docker installation process  
- Running container (`docker ps`)  
- Netdata dashboard displaying system metrics  

---

## Conclusion

This project helped me better understand how system resources behave in real time and how Docker simplifies deploying applications. Using Netdata, I was able to visualize system performance data and connect it to the concepts I have been learning in my home lab.

---

## Sources

- https://github.com/netdata/netdata
