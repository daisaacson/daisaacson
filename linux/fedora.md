# Fedora

## Snapper

```shell
dnf install snapper
sudo snapper -c home create-config /home
sudo systemctl enable --now snapper-timeline.timer snapper-cleanup.timer
```

## Docker

```shell
dnf install docker-compose
# for root-less mode
echo 'ip_tables' | sudo tee  /etc/modules-load.d/ip_tables.conf
# to listen on port 80
echo 'net.ipv4.ip_unprivileged_port_start=80' | sudo tee /etc/sysctl.d/80-container.conf
sudo sysctl -f /etc/sysctl.d/80-container.conf 
```

## Podman

Need to figure out how to get from docker compose with bind mounts to quadlets and systemd files

```