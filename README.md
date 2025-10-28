# HNG13 STAGE 2 DEVOPS: Blue/Green with Nginx (Automatic Failover + Manual toggle)
**Author**: Vianney Kimuri

### Overview

This project implements a Blue/Green deployment strategy using Nginx as a reverse proxy
with automatic failover capabilities. When the primary service (Blue) fails or becomes unresponsive, Nginx automatically switches traffic to the backup service (Green) without any client-facing downtime.

### Key Features

- **Zero-downtime failover**: Automatic switch from Blue to Green on failure
- **Health-based routing**: Only uses backup when primary fails
- **Header preservation**: Forwards `X-App-Pool` and `X-Release-Id` headers to clients
- **Configurable via environment variables**: Support switching between Blue/Green as primary
- **Docker Compose orchestration**: Simple deployment with multi-container setup

### Architecture 

Internet -> Nginx (port 8080) -> Blue Service (port 8081) [Primary] -> Green Service (port 8082) [Backup] 

## ⚙️ Setup Instructions

### 1. Clone and Navigate

```bash
git clone <repo-url>
cd hng13-stage2-devops
```

### 2. Configure Environment Variables

Copy the example environment file and fill in the required values:

```bash
cp .env.example .env
```

Edit `.env` with your configuration:

```bash
# Service Images
BLUE_IMAGE=<image-registry>/blue:latest
GREEN_IMAGE=<image-registry>/green:latest

# Active Pool (primary service)
ACTIVE_POOL=blue

# Release IDs for tracking
RELEASE_ID_BLUE=v1.0.0
RELEASE_ID_GREEN=v1.0.1

# Optional: Port configuration
PORT=8080
```

### 3. Start the Services

```bash
docker compose up -d
```

This will:
1. Start the `template-setup` service to generate nginx config
2. Start the Blue and Green application services
3. Start Nginx with the generated configuration

### 4. Verify Deployment

Check service status:

```bash
docker compose ps
```

Test the endpoint:

```bash
curl -i http://localhost:8080/version
```

You should see:
- `X-App-Pool: blue` (or green if ACTIVE_POOL=green)
- `X-Release-Id: <your-release-id>`
- HTTP 200 status
## 🧪 Testing Failover

### Test 1: Verify Primary Service

```bash
# Make several requests - all should go to Blue
for i in {1..5}; do
  curl -i http://localhost:8080/version
  sleep 1
done
```

All responses should show `X-App-Pool: blue`.

### Test 2: Simulate Blue Failure

```bash
# Induce chaos on Blue (simulate failures)
curl -X POST http://localhost:8081/chaos/start?mode=error

# Make requests through Nginx
curl -i http://localhost:8080/version
```

Expected result: Requests automatically switch to Green (`X-App-Pool: green`)

### Test 3: Stop Chaos

```bash
# Stop the simulated failures
curl -X POST http://localhost:8081/chaos/stop

# Verify traffic returns to Blue
curl -i http://localhost:8080/version
```