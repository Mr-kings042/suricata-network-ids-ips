# Suricata Configuration

This directory contains the Suricata YAML configuration used as the basis
for the project implementation.

The monitoring interface is eth1.

The laboratory network is 192.168.100.0/24.

The configuration was designed for Suricata 8.0.8 on Kali Linux.

## Important

The configuration may require adjustments when used on another machine.

Review the following settings before running Suricata:

- HOME_NET
- Network interface under af-packet
- Default rule path
- Rule file locations

Validate the configuration with:

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml
Do not overwrite an existing system configuration without making a backup.

## 9.3 Create an evidence collection script

This script extracts your two custom rule alerts from the system logs into the repository.

Run:

```bash
nano scripts/collect-evidence.sh


Paste:
#!/bin/bash

set -e

PROJECT_DIR="$HOME/suricata-network-ids-ips"
LOG_DIR="/var/log/suricata"

mkdir -p "$PROJECT_DIR/evidence/logs"

echo "[1/4] Collecting ICMP fast.log alerts..."

sudo grep 'LOCAL ALERT: ICMP Echo Request Detected' \
    "$LOG_DIR/fast.log" \
    > "$PROJECT_DIR/evidence/logs/fast-icmp-alerts.log" || true

echo "[2/4] Collecting TCP SYN fast.log alerts..."

sudo grep 'LOCAL ALERT: Possible TCP SYN Port Scan' \
    "$LOG_DIR/fast.log" \
    > "$PROJECT_DIR/evidence/logs/fast-tcp-syn-alerts.log" || true

echo "[3/4] Collecting ICMP eve.json events..."

sudo grep '"signature_id":1000001' \
    "$LOG_DIR/eve.json" \
    > "$PROJECT_DIR/evidence/logs/eve-icmp-alerts.json" || true

echo "[4/4] Collecting TCP SYN eve.json events..."

sudo grep '"signature_id":1000002' \
    "$LOG_DIR/eve.json" \
    > "$PROJECT_DIR/evidence/logs/eve-tcp-syn-alerts.json" || true

sudo chown -R "$(id -u):$(id -g)" "$PROJECT_DIR/evidence/logs"

echo
echo "Evidence collection completed."
echo "Review the files before committing them to GitHub."

wc -l "$PROJECT_DIR"/evidence/logs/*


Save the file and make it executable:
chmod +x scripts/collect-evidence.sh


Whenever you want to refresh the selected log evidence, run:
./scripts/collect-evidence.sh


