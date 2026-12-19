# SenseWire – IoT Remote Monitoring Platform

This repository contains an IoT remote-monitoring solution assembled with multiple components maintained in separate Git submodules.

## Components

The repository's `.gitmodules` configuration references these upstream projects:

| Component | Upstream repository |
|---|---|
| Web UI | [Azure IoT PCS remote monitoring web UI](https://github.com/Azure/azure-iot-pcs-remote-monitoring-webui) |
| CLI | [Azure PCS CLI](https://github.com/Azure/pcs-cli) |
| Services | [Azure remote monitoring services (.NET)](https://github.com/Azure/remote-monitoring-services-dotnet) |

Other top-level folders include `docs/`, `scripts/` and `reverse-proxy/`.

## Local deployment

The existing project documentation describes a Docker Compose-based local setup:

1. Install Docker and Docker Compose.
2. From the repository root, navigate to `scripts/local`.
3. Run:
   ```bash
   docker-compose up
   ```
4. Open [http://localhost:8080](http://localhost:8080).

Deployment requirements may vary with the versions of the upstream submodules and their dependencies. Check the corresponding upstream documentation before using this setup.

## Clone with submodules

To retrieve the referenced component repositories when cloning:

```bash
git clone --recurse-submodules https://github.com/SAISUDHEERREDDY/SenseWire.git
```

If already cloned:

```bash
git submodule update --init --recursive
```

## Attribution

The repository references code maintained by the Azure projects linked above. Please review their respective licenses and contribution history when reusing or redistributing components.

---

Repository maintainer: [SAISUDHEERREDDY](https://github.com/SAISUDHEERREDDY)
