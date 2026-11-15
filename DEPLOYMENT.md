# Wayne Club Website — Development & Deployment

This document covers the local development, container build, and production deployment workflows for [wayneclub.com](https://wayneclub.com).

---

## Repository Layout

- `website/` — Source HTML, translations, assets, build scripts and test suite
- `Dockerfile` — Multi-stage reproducible Nginx image build
- `.github/workflows/container.yml` — Automated CI testing and GHCR image publishing
- `ops/` — Operational configs and monitoring utilities

---

## Local Development

```sh
# Navigate to the website directory
cd website

# Install dependencies
npm ci

# Build static multi-lingual pages
npm run build

# Run linting and sanity checks
npm run check

# Execute test suite
npm test
```

### Docker Local Preview

From the repository root:

```sh
docker build -t wayneclub-website .
docker run --rm -p 8080:80 wayneclub-website
```

Open `http://localhost:8080` to verify the production build container.

---

## Production Deployment

Production follows a **container-first** automated deployment workflow:

1. **Continuous Integration**: Pushing to the `main` branch triggers GitHub Actions.
2. **Build & Test**: GitHub Actions runs validation checks, builds the static assets, and builds the Docker image.
3. **Container Registry**: Verified images are published to GitHub Container Registry (`ghcr.io/wayneclub/wayneclub:latest`).
4. **Compose & Watchtower**: The production host runs the container via Docker Compose. Watchtower checks for updated images and gracefully rolls over to the new release.
5. **Runtime Isolation**: The host does not mount raw source files into Nginx. Runtime data and configuration are mounted separately as read-only volumes where appropriate.

For complete frontend implementation details, design guidelines, and testing matrix, refer to [`website/README.md`](website/README.md).
