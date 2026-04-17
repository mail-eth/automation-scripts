# Automation Scripts

VPS setup, cron jobs, and deployment guides for automated trading.

## Scripts

### Cron Jobs

| Script | Schedule | Description |
|--------|----------|-------------|
| run_cycle.sh | */5 * * * * | Run trading cycle every 5 min |
| run_qa.sh | 0 * * * * | Run QA audit every hour |
| restart_dash.sh | @reboot | Restart dashboard on reboot |

### Setup Scripts

- `setup_vps.sh` - Initial VPS setup
- `install_dependencies.sh` - Install Python deps

## VPS Setup Guide

### 1. Connect to VPS
```bash
ssh root@YOUR_VPS_IP
```

### 2. Install Python
```bash
apt update && apt install -y python3 python3-pip
```

### 3. Clone Trading Bot
```bash
cd /root
git clone https://github.com/mail-eth/trading-swarm.git
cd trading-swarm
bash setup.sh
```

### 4. Configure API Keys
```bash
cp .env.example binance.env
nano binance.env
```

### 5. Setup Cron
```bash
crontab -e
*/5 * * * * cd /root/trading-swarm && python3 mean_reversion.py >> /var/log/trading.log 2>&1
```

## Security

- Use API keys with trade permissions only
- Enable 2FA on VPS
- Use fail2ban
- Keep .env files private

---

Built by Ellie 💜
