# K8s Docker Build: Use Slim Images

Kevin Hardening Plan: 

- <https://dejavuai.atlassian.net/wiki/x/AoDgH>  
- [CSK-918](https://dejavuai.atlassian.net/browse/CSK-918)

> When I'm building Kubernetes Docker images is it standard to include linux tools such as VIM, ifconfig, curl and netstat to deploy in the image?


**No, it is not standard** to include debugging tools like **VIM**, **ifconfig**, **curl**, or **netstat** in production Kubernetes Docker images.

Best practices and community discussions emphasize several reasons for excluding these tools:

- **Security and Attack Surface**: Including unnecessary binaries increases the image size and potential attack vectors. Security-conscious organizations prefer **"distroless"** images or minimal base images (like Alpine) that contain only the application code and its strict dependencies.
- **Rootless Constraints**: Modern Kubernetes deployments often run containers as non-root users, which restricts the ability to install additional packages (via `apt-get` or `yum`) at runtime. This makes pre-including tools difficult and often discouraged for production stability.
- **Separation of Concerns**: Kubernetes is designed for orchestration, not CI/CD or image building. Tools like **Kaniko** or **Buildah** are recommended for building images securely without a Docker daemon, but the resulting production images should remain lean.

For troubleshooting, the standard approach is to use **ephemeral debug containers** or specialized images such as:

- **nicolaka/netshoot**: A popular image containing a wide array of network and debugging tools.
- **digitalocean/doks-debug**: A Kubernetes-specific debug image.
- **busybox**: A minimal image often used for quick, one-off connectivity tests (e.g., `ping`, `curl`) without bloating the application image.

These tools are intended for temporary investigative sessions (e.g., `kubectl debug`) rather than permanent inclusion in deployed application containers.
