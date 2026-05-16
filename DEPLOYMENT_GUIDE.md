# Floating Extractor - Deployment Guide

Complete guide for deploying the AI-Powered Code Intelligence Platform to production on Linux.

## 📋 Table of Contents

1. [Prerequisites](#prerequisites)
2. [Server Setup](#server-setup)
3. [Installation](#installation)
4. [Configuration](#configuration)
5. [Building](#building)
6. [Deployment](#deployment)
7. [Monitoring](#monitoring)
8. [Troubleshooting](#troubleshooting)
9. [Maintenance](#maintenance)

---

## Prerequisites

### System Requirements

**Minimum:**
- CPU: 4 cores
- RAM: 8GB
- Storage: 50GB SSD
- OS: Ubuntu 20.04+ / Debian 11+ / CentOS 8+

**Recommended:**
- CPU: 8 cores
- RAM: 16GB
- Storage: 100GB SSD
- OS: Ubuntu 22.04 LTS

### Software Requirements

- **Node.js** 18.x or higher
- **npm** 9.x or higher
- **Docker** 24.x or higher
- **Docker Compose** 2.x or higher
- **Git** 2.x or higher

---

## Server Setup

### 1. Update System

```bash
sudo apt update && sudo apt upgrade -y
```

### 2. Install Node.js

```bash
# Install Node.js 18.x
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs

# Verify installation
node --version  # Should be v18.x.x
npm --version   # Should be 9.x.x
```

### 3. Install Docker

```bash
# Install Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# Add user to docker group
sudo usermod -aG docker $USER

# Start Docker service
sudo systemctl enable docker
sudo systemctl start docker

# Verify installation
docker --version
```

### 4. Install Docker Compose

```bash
# Install Docker Compose
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

# Verify installation
docker-compose --version
```

### 5. Configure Firewall

```bash
# Allow SSH
sudo ufw allow 22/tcp

# Allow HTTP/HTTPS
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# Allow application ports
sudo ufw allow 3000/tcp  # UI
sudo ufw allow 3001/tcp  # API
sudo ufw allow 7474/tcp  # Neo4j Browser
sudo ufw allow 7687/tcp  # Neo4j Bolt

# Enable firewall
sudo ufw enable
```

---

## Installation

### 1. Clone Repository

```bash
# Create application directory
sudo mkdir -p /opt/floating-extractor
sudo chown $USER:$USER /opt/floating-extractor

# Clone repository
cd /opt/floating-extractor
git clone <your-repo-url> .
```

### 2. Install Dependencies

```bash
# Install all dependencies
npm install

# This will install dependencies for all workspaces
```

### 3. Set Up Environment Variables

```bash
# Copy example environment file
cp .env.example .env

# Edit with your configuration
nano .env
```

**Required Environment Variables:**

```env
# GitHub Configuration
GITHUB_WEBHOOK_SECRET=<generate-secure-secret>
GITHUB_TOKEN=<your-github-personal-access-token>

# Neo4j Configuration
NEO4J_URI=bolt://localhost:7687
NEO4J_USER=neo4j
NEO4J_PASSWORD=<generate-secure-password>

# Redis Configuration
REDIS_URL=redis://localhost:6379

# PostgreSQL Configuration (Optional)
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_USER=floating_user
POSTGRES_PASSWORD=<generate-secure-password>
POSTGRES_DB=floating_extractor

# API Configuration
API_PORT=3001
UI_PORT=3000

# AI Configuration
IBM_WATSONX_API_KEY=<your-ibm-watsonx-api-key>
IBM_WATSONX_PROJECT_ID=<your-project-id>

# Environment
NODE_ENV=production

# Logging
LOG_LEVEL=info
```

---

## Configuration

### 1. Neo4j Configuration

Edit `docker-compose.yml` to set secure passwords:

```yaml
neo4j:
  environment:
    - NEO4J_AUTH=neo4j/<your-secure-password>
```

### 2. Nginx Reverse Proxy (Recommended)

```bash
# Install Nginx
sudo apt install -y nginx

# Create configuration
sudo nano /etc/nginx/sites-available/floating-extractor
```

**Nginx Configuration:**

```nginx
server {
    listen 80;
    server_name your-domain.com;

    # UI
    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }

    # API
    location /api {
        proxy_pass http://localhost:3001;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }

    # WebSocket
    location /ws {
        proxy_pass http://localhost:3001;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";
        proxy_set_header Host $host;
    }
}
```

```bash
# Enable site
sudo ln -s /etc/nginx/sites-available/floating-extractor /etc/nginx/sites-enabled/

# Test configuration
sudo nginx -t

# Restart Nginx
sudo systemctl restart nginx
```

### 3. SSL Certificate (Let's Encrypt)

```bash
# Install Certbot
sudo apt install -y certbot python3-certbot-nginx

# Obtain certificate
sudo certbot --nginx -d your-domain.com

# Auto-renewal is configured automatically
```

---

## Building

### 1. Build All Services

```bash
cd /opt/floating-extractor

# Build all services
npm run build

# This compiles TypeScript to JavaScript for all services
```

### 2. Build Docker Images

```bash
# Build all Docker images
docker-compose build

# Or build specific service
docker-compose build github-listener
```

---

## Deployment

### Method 1: Docker Compose (Recommended)

```bash
# Start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Check status
docker-compose ps
```

### Method 2: PM2 Process Manager

```bash
# Install PM2
sudo npm install -g pm2

# Start services
pm2 start ecosystem.config.js

# Save PM2 configuration
pm2 save

# Setup PM2 to start on boot
pm2 startup
sudo env PATH=$PATH:/usr/bin pm2 startup systemd -u $USER --hp /home/$USER
```

**Create `ecosystem.config.js`:**

```javascript
module.exports = {
  apps: [
    {
      name: 'github-listener',
      cwd: './github-listener',
      script: 'dist/index.js',
      instances: 2,
      exec_mode: 'cluster',
      env: {
        NODE_ENV: 'production',
        PORT: 3001
      }
    },
    {
      name: 'ui',
      cwd: './ai-assistant-ui',
      script: 'node_modules/next/dist/bin/next',
      args: 'start',
      instances: 1,
      env: {
        NODE_ENV: 'production',
        PORT: 3000
      }
    }
  ]
};
```

### Method 3: Systemd Services

Create service files for each component:

```bash
sudo nano /etc/systemd/system/floating-extractor-api.service
```

```ini
[Unit]
Description=Floating Extractor API
After=network.target

[Service]
Type=simple
User=your-user
WorkingDirectory=/opt/floating-extractor/github-listener
Environment=NODE_ENV=production
ExecStart=/usr/bin/node dist/index.js
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
# Enable and start service
sudo systemctl enable floating-extractor-api
sudo systemctl start floating-extractor-api

# Check status
sudo systemctl status floating-extractor-api
```

---

## Monitoring

### 1. Health Checks

```bash
# Check API health
curl http://localhost:3001/health

# Check UI
curl http://localhost:3000

# Check Neo4j
curl http://localhost:7474

# Check Redis
redis-cli ping
```

### 2. Log Monitoring

```bash
# Docker logs
docker-compose logs -f

# PM2 logs
pm2 logs

# Systemd logs
sudo journalctl -u floating-extractor-api -f
```

### 3. Resource Monitoring

```bash
# Install monitoring tools
sudo apt install -y htop iotop nethogs

# Monitor resources
htop

# Monitor Docker containers
docker stats
```

### 4. Set Up Monitoring Stack (Optional)

```bash
# Add to docker-compose.yml
prometheus:
  image: prom/prometheus
  ports:
    - "9090:9090"
  volumes:
    - ./prometheus.yml:/etc/prometheus/prometheus.yml

grafana:
  image: grafana/grafana
  ports:
    - "3002:3000"
  depends_on:
    - prometheus
```

---

## Troubleshooting

### Common Issues

#### 1. Port Already in Use

```bash
# Find process using port
sudo lsof -i :3000

# Kill process
sudo kill -9 <PID>
```

#### 2. Docker Permission Denied

```bash
# Add user to docker group
sudo usermod -aG docker $USER

# Log out and log back in
```

#### 3. Neo4j Connection Failed

```bash
# Check Neo4j logs
docker logs floating-extractor-neo4j

# Restart Neo4j
docker-compose restart neo4j

# Verify connection
docker exec -it floating-extractor-neo4j cypher-shell -u neo4j -p password123
```

#### 4. Out of Memory

```bash
# Increase Node.js memory limit
export NODE_OPTIONS="--max-old-space-size=4096"

# Or in package.json scripts:
"start": "node --max-old-space-size=4096 dist/index.js"
```

#### 5. Build Failures

```bash
# Clean and rebuild
npm run clean
rm -rf node_modules */node_modules
npm install
npm run build
```

---

## Maintenance

### Regular Tasks

#### Daily
- Monitor logs for errors
- Check disk space
- Verify all services are running

#### Weekly
- Review performance metrics
- Check for security updates
- Backup databases

#### Monthly
- Update dependencies
- Review and optimize queries
- Clean up old logs

### Backup Strategy

```bash
# Backup Neo4j
docker exec floating-extractor-neo4j neo4j-admin dump --database=neo4j --to=/backups/neo4j-backup.dump

# Backup Redis
docker exec floating-extractor-redis redis-cli SAVE
docker cp floating-extractor-redis:/data/dump.rdb ./backups/

# Backup PostgreSQL
docker exec floating-extractor-postgres pg_dump -U floating_user floating_extractor > backups/postgres-backup.sql
```

### Update Procedure

```bash
# Pull latest changes
cd /opt/floating-extractor
git pull origin main

# Install new dependencies
npm install

# Rebuild
npm run build

# Restart services
docker-compose down
docker-compose up -d

# Or with PM2
pm2 restart all
```

---

## Security Best Practices

1. **Use strong passwords** for all services
2. **Enable firewall** and restrict ports
3. **Use SSL/TLS** for all connections
4. **Regular security updates**
5. **Implement rate limiting**
6. **Use environment variables** for secrets
7. **Regular backups**
8. **Monitor logs** for suspicious activity
9. **Use non-root users** for services
10. **Keep dependencies updated**

---

## Performance Optimization

### 1. Neo4j Tuning

```bash
# Edit Neo4j configuration
docker exec -it floating-extractor-neo4j bash
nano /var/lib/neo4j/conf/neo4j.conf
```

```properties
# Increase heap size
dbms.memory.heap.initial_size=2G
dbms.memory.heap.max_size=4G

# Increase page cache
dbms.memory.pagecache.size=2G
```

### 2. Node.js Optimization

```bash
# Use cluster mode
pm2 start app.js -i max

# Enable production mode
export NODE_ENV=production
```

### 3. Redis Optimization

```bash
# Configure Redis
docker exec -it floating-extractor-redis redis-cli CONFIG SET maxmemory 1gb
docker exec -it floating-extractor-redis redis-cli CONFIG SET maxmemory-policy allkeys-lru
```

---

## Support

For issues or questions:
- Open an issue on GitHub
- Check documentation at `/docs`
- Review logs for error messages

---

**Deployment completed! Your Floating Extractor platform is now running in production.**