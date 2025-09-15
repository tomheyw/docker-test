# Base Python image
FROM python:3.12-slim

# Environment variables
ENV DEBIAN_FRONTEND=noninteractive
ENV WORKSPACE=/workspace
ENV VENV_DIR=/home/vscode/.venv
ENV PATH="$VENV_DIR/bin:$PATH"

# Install system dependencies
RUN apt-get update && apt-get install -y \
    build-essential \
    git \
    curl \
    bash \
    && rm -rf /var/lib/apt/lists/*

# Create non-root user
ARG USERNAME=vscode
ARG USER_UID=1000
ARG USER_GID=1000
RUN groupadd --gid $USER_GID $USERNAME \
    && useradd --uid $USER_UID --gid $USER_GID -m $USERNAME

# Create workspace dir and set ownership
RUN mkdir -p $WORKSPACE \
    && chown -R $USERNAME:$USERNAME $WORKSPACE

# Switch to non-root user
USER $USERNAME
WORKDIR $WORKSPACE

# Copy project files
COPY --chown=$USERNAME:$USERNAME . $WORKSPACE

# Create Python virtual environment outside the project folder
RUN python -m venv $VENV_DIR \
    && $VENV_DIR/bin/pip install --upgrade pip 

RUN $VENV_DIR/bin/pip install uv

# Auto-activate venv for bash
SHELL ["/bin/bash", "-c"]
RUN echo "source $VENV_DIR/bin/activate" >> ~/.bashrc

# Default shell
CMD ["bash"]