# Docker Hardened Image

Brave AI Query:

<https://search.brave.com/search?q=dhi.io+hardened+image+installing+pip3+requirements.txt&source=web&summary=1&conversation=092471c7b5d3209cef2b223cdab05cb558ad> 

> dhi.io hardened image installing pip3 requirements.txt

---

 To install requirements from a `requirements.txt` file using `pip3` (or `pip`) in a **Docker Hardened Image (DHI)**, you must use a **multi-stage Dockerfile** to leverage the `-dev` variant for the build stage, as runtime images do not include a shell or package manager.

1. **Use the **`-dev`** variant for installation** The build stage uses an image tag ending in `-dev` (e.g., `dhi.io/python:3.12-debian13-dev` or `dhi.io/pytorch:2.9.0-cuda12.9-cudnn9-python3.12-debian13-dev`). This stage includes a shell, `pip`, and build tools.
2. **Install dependencies in the build stage** Copy your `requirements.txt` and run `pip install` with the `--no-cache-dir` flag to keep the image small. It is recommended to use a virtual environment (`venv`) to isolate dependencies.
3. **Copy to the runtime stage** The final runtime stage uses the same tag **without** the `-dev` suffix (e.g., `dhi.io/python:3.12-debian13`). Copy the installed `venv` from the build stage to this minimal image, which runs as a non-root user and contains no shell.

**Example Dockerfile:**

```
# syntax=docker/dockerfile:1

## -----------------------------------------------------
## Build stage (use tag with -dev suffix)
FROM dhi.io/python:3.12-debian13-dev AS build-stage
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1
ENV PATH="/app/venv/bin:$PATH"

WORKDIR /app
RUN python -m venv /app/venv
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

## -----------------------------------------------------
## Final runtime stage (use same tag without -dev suffix)
FROM dhi.io/python:3.12-debian13 AS runtime-stage
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1
ENV PATH="/app/venv/bin:$PATH"

WORKDIR /app
# Copy only the venv from the build stage
COPY --from=build-stage /app/venv /app/venv
COPY app.py .

# Use exec form with double quotes as there is no shell
CMD ["python", "/app/app.py"]
```

**Key Constraints:**

- **No Shell in Runtime:** Runtime images do not have `/bin/sh` or `/bin/bash`. You cannot use `docker exec -it container sh`. Use **Docker Debug** for troubleshooting. 
- **Exec Form CMD:** Always use `CMD ["python", "script.py"]` instead of `CMD python script.py` because the runtime image lacks a shell to interpret the string. 
- **Authentication:** You must run `docker login dhi.io` before pulling these images. 
- **GPU Support:** If using PyTorch images, add `--gpus all` when running the container to enable GPU acceleration.
