# Docker in WSL without Docker Desktop

Brave Browser Search Query ([URL To Search](https://search.brave.com/search?q=How+do+I+run+docker+containers+on+local+windows+without+docker+desktop%3F&conversation=0968b6071512f7b2f1d1ed7bd156b924178c)): 

> How do I run docker containers on local windows without docker desktop?


To run Docker containers on **Windows** without **Docker Desktop**, you must install the **Docker Engine** inside **WSL2** (Windows Subsystem for Linux) and expose it via **TCP** to the Windows host.

**WSL2 as the Engine** Install **WSL2** and a Linux distribution (e.g., Ubuntu). Install the **Docker Engine** inside the WSL2 distribution using standard Linux package managers. Configure the Docker daemon in WSL2 to listen on a TCP port (typically **2375**) by editing `/etc/docker/daemon.json` or using a systemd override.

**Windows CLI Configuration** Download the standalone **Docker CLI** binaries for Windows and add them to your system **PATH**. Set the `DOCKER_HOST` environment variable on Windows to point to the WSL2 daemon (e.g., `tcp://localhost:2375`). For plugins like **Docker Compose** and **Buildx**, download the corresponding Windows binaries and place them in the `%USERPROFILE%\.docker\cli-plugins\` directory.

- **Prerequisites**: **WSL2**, **Administrator** access, and **Firewall** rules allowing inbound TCP traffic on port **2375**.
- **Security Note**: Exposing the Docker daemon over TCP without TLS allows any local process to control Docker; restrict access to trusted environments or configure TLS.
- **Alternative**: You can run the **Docker Daemon** natively on Windows by enabling **Hyper-V** and **Containers** features, registering the daemon as a service, and using the Windows **Docker CLI** binaries.
