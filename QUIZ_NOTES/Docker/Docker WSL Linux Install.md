# Docker WSL Linux Install

To install and enable the Docker service in WSL Ubuntu 22.04:

1. Install Docker:

```
sudo apt-get update && sudo apt-get install docker.io
```
2. Start the service:

```
sudo service docker start
```
3. Enable it to start on boot (if systemd is enabled):

```
sudo systemctl enable docker
```

Ensure `/etc/wsl.conf` has `systemd = true` and run `wsl --shutdown` in PowerShell to restart WSL if needed.
