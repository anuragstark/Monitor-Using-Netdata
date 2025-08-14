# Netdata System Monitoring

## Overview

Netdata is a powerful, open-source monitoring tool that provides real-time system performance metrics with beautiful visualizations. This guide covers setting up Netdata using Docker with automatic cloud integration for enhanced monitoring capabilities across multiple nodes.

## Prerequisites

- Docker installed on your system
- Docker Compose (optional but recommended)
- Internet connection for downloading images and cloud connectivity
- Netdata Cloud account (free at https://app.netdata.cloud)

## Getting Your Cloud Credentials

Before setting up Netdata, you'll need to obtain your cloud integration credentials:

1. Visit https://app.netdata.cloud and create/login to your account
2. Click "Add Nodes" → Choose "Linux"
3. Copy the provided claim token, room UUID, and URL from the installation command

## Setup Methods

### Method 1: Docker Run Command (Quick Start)

```bash
# First, stop any existing Netdata containers
docker stop netdata
docker rm netdata

# Remove old volumes for fresh claim (only needed for first setup)
docker volume rm netdata_lib netdata_cache

# Run with cloud integration
docker run -d --name=netdata \
  -p 19999:19999 \
  -v netdata_lib:/var/lib/netdata \
  -v netdata_cache:/var/cache/netdata \
  --cap-add SYS_PTRACE \
  --security-opt apparmor=unconfined \
  -e NETDATA_CLAIM_TOKEN="YOUR_CLAIM_TOKEN_HERE" \
  -e NETDATA_CLAIM_ROOMS="YOUR_ROOM_UUID_HERE" \
  -e NETDATA_CLAIM_URL="https://app.netdata.cloud" \
  netdata/netdata
```

### Method 2: Docker Compose (Recommended)

Create a `docker-compose.yml` file:

```yaml
version: "3.8"

services:
  netdata:
    image: netdata/netdata
    container_name: netdata
    ports:
      - "19999:19999"
    cap_add:
      - SYS_PTRACE
    security_opt:
      - apparmor=unconfined
    environment:
      NETDATA_CLAIM_TOKEN: "YOUR_CLAIM_TOKEN_HERE"
      NETDATA_CLAIM_ROOMS: "YOUR_ROOM_UUID_HERE"
      NETDATA_CLAIM_URL: "https://app.netdata.cloud"
    volumes:
      - netdata_lib:/var/lib/netdata
      - netdata_cache:/var/cache/netdata
      - /etc/passwd:/host/etc/passwd:ro
      - /etc/group:/host/etc/group:ro
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /etc/os-release:/host/etc/os-release:ro
    restart: unless-stopped

volumes:
  netdata_lib:
  netdata_cache:
```

#### Running with Docker Compose

```bash
# Clean up existing containers and volumes (for fresh claim)
docker stop netdata
docker rm netdata
docker volume rm netdata_lib netdata_cache

# Start with compose
docker compose up -d
```

## Environment Variables Explained

| Variable | Description |
|----------|-------------|
| `NETDATA_CLAIM_TOKEN` | Authentication token from Netdata Cloud |
| `NETDATA_CLAIM_ROOMS` | Room UUID where the node will appear |
| `NETDATA_CLAIM_URL` | Netdata Cloud URL (usually https://app.netdata.cloud) |

## Accessing Your Dashboards

### Local Dashboard
```
http://localhost:19999
```

### Cloud Dashboard
```
https://app.netdata.cloud
```

After successful setup, your node should automatically appear in your Netdata Cloud space within 10-30 seconds.

## Troubleshooting

### Private Token Prompt in Browser

If the local dashboard asks for a private token, it means the cloud claim failed:

1. **Check container logs:**
   ```bash
   docker logs netdata
   ```

2. **Verify environment variables:**
   ```bash
   docker exec netdata printenv | grep NETDATA
   ```

3. **Fresh claim required:**
   - Stop container: `docker stop netdata`
   - Remove container: `docker rm netdata`
   - Remove volumes: `docker volume rm netdata_lib netdata_cache`
   - Restart with correct credentials

### Manual Claiming (Alternative Method)

If automatic claiming doesn't work, you can manually claim inside the container:

```bash
# Enter the container
docker exec -it netdata /bin/bash

# Inside container - use the claim script from Netdata Cloud
bash <(curl -Ss https://my-netdata.io/claim.sh) \
  -token YOUR_TOKEN_HERE \
  -rooms YOUR_ROOM_UUID_HERE \
  -url https://app.netdata.cloud
```

**Note:** The kickstart script (`https://get.netdata.cloud/kickstart.sh`) will NOT work inside Docker containers as it's designed for full OS installations.

## Key Features

### System Metrics
- **CPU Usage**: Real-time utilization, load averages, per-core metrics
- **Memory**: RAM usage, swap utilization, memory allocation patterns
- **Disk I/O**: Read/write operations, disk space, I/O latency
- **Network**: Interface traffic, packet statistics, connection tracking
- **Processes**: Resource consumption, process lifecycle

### Container Monitoring
- Docker container resource usage
- Container health and status
- Per-container CPU and memory metrics
- Container lifecycle events

### Cloud Features
- **Multi-node Monitoring**: Monitor multiple systems from one interface
- **Alerts**: Configure thresholds and get notifications
- **Team Collaboration**: Share dashboards with team members
- **Historical Data**: Access extended data retention
- **Custom Dashboards**: Create personalized metric views

## Container Management

```bash
# Check status
docker ps | grep netdata

# View logs
docker logs netdata

# Restart
docker restart netdata

# Stop
docker stop netdata

# Update image
docker pull netdata/netdata
docker compose down
docker compose up -d
```

## Data Persistence

The setup includes persistent volumes:
- `netdata_lib`: Configuration, database, and claim information
- `netdata_cache`: Temporary cache and processing data

**Important:** These volumes preserve your claim status and historical metrics across container restarts.

## Security Considerations

- **Network Access**: Secure port 19999 with firewall rules
- **Cloud Tokens**: Keep tokens secure and rotate periodically
- **Production Use**: Consider implementing reverse proxy with authentication
- **Container Security**: The `SYS_PTRACE` capability is required for process monitoring

## Performance Optimization

1. **Resource Allocation**: Ensure adequate CPU and memory for the Docker host
2. **Data Retention**: Configure retention policies based on storage capacity
3. **Collection Intervals**: Adjust metric collection frequency as needed
4. **Network Stability**: Maintain reliable internet connection for cloud features

## Updating Netdata

```bash
# Pull latest image
docker pull netdata/netdata

# Recreate container (data persists in volumes)
docker compose down
docker compose up -d
```

## Support Resources

- **Documentation**: [Netdata Official Docs](https://docs.netdata.cloud)
- **Forums**: [Community Forums](https://community.netdata.cloud/)

## Common Use Cases

- **DevOps Monitoring**: Track application and infrastructure performance
- **Capacity Planning**: Monitor resource trends and plan scaling
- **Incident Response**: Real-time alerts and detailed metrics during outages
- **Performance Tuning**: Identify bottlenecks and optimization opportunities

---
