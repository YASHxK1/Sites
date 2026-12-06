FROM tsl0922/ttyd:latest

# Local, disposable test image.
#
# Login is baked in on purpose so the container starts with a plain
# `docker compose up` and can be reset by deleting the image:
#
#   docker compose down
#   docker image rm sites-ttyd
#   docker compose up -d --build
#
# Do not publish this image or deploy it anywhere public: the credential
# below is stored in the image config in plain text.
#
# Login: admin / localdev
# Override at runtime (optional): -e TTYD_CREDENTIAL='user:pass'

# Install terminal utilities and create a real, unprivileged login user.
USER root
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        tmux \
        curl \
        ca-certificates \
        nodejs \
        npm \
        sudo \
    && rm -rf /var/lib/apt/lists/* \
    && useradd --uid 10001 --create-home --shell /bin/bash terminal \
    && echo 'terminal ALL=(ALL) NOPASSWD:ALL' > /etc/sudoers.d/terminal \
    && chmod 0440 /etc/sudoers.d/terminal \
    && chown -R 10001:10001 /home/terminal

USER terminal
ENV HOME=/home/terminal
WORKDIR /home/terminal

EXPOSE 10000

# Hardcoded local credential; TTYD_CREDENTIAL still wins if set.
CMD ["sh", "-c", "exec ttyd -i 0.0.0.0 -p \"${PORT:-10000}\" -c \"${TTYD_CREDENTIAL:-admin:localdev}\" -W bash"]
