FROM mcr.microsoft.com/devcontainers/base:bookworm

# uv binary bemásolása a hivatalos uv image-ből
COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /usr/local/bin/

ENV UV_LINK_MODE=copy \
    UV_PYTHON_PREFERENCE=only-managed

# Python 3.13 telepítése uv-vel (nem kell rendszer python)
RUN uv python install 3.13

WORKDIR /workspace
