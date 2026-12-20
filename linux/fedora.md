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

## Backups

Doing it [by hand](https://archive.kernel.org/oldwiki/btrfs.wiki.kernel.org/index.php/Incremental_Backup.html#Doing_it_by_hand.2C_step_by_step) for now

```bash
mnt="/mnt"
sudo cryptsetup luksOpen /dev/sdb1 nvme
sudo mount -o noatime,lazytime,discard=async,compress-force=zstd:1,space_cache=v2,x-systemd.device-timeout=0 /dev/mapper/nvme ${mnt}

server="d-1.phoeb.us"
tag="m.2USB"
dst="${mnt}/backups/${server}"
# Bootstrap
#ssh ${server} sudo btrfs send /home/.snapshots/1/snapshot | pv | sudo btrfs receive "${dst}/home/"

for config in home; do
  echo "== ${config} =="
  # get sudo to password, so it's not burried in pipeline output
  sudo ls ${dst}
  # subvolume path
  subvol=$(ssh ${server} sudo snapper list-configs | grep $config | awk '{print $3}')
  # prevous snapshot ID
  old=$(ssh ${server} sudo snapper -c $config list | grep "${tag}" | tail -1 | awk '{print $1}')
  # move old snapshot out of the way
  sudo mv "${dst}/${config}"/{snapshot,old}
  # create a new snapshot
  new=$(ssh ${server} sudo snapper -c $config create -p -d "${tag}")
  # send delta to backup device
  ssh ${server} sudo btrfs send -p "${subvol}/.snapshots/${old}/snapshot" "${subvol}/.snapshots/${new}/snapshot" | pv | sudo btrfs receive "${dst}/${config}/"
  # untag old snapshot
  if [ $(( $? )) -eq 0 ]; then
    ssh ${server} sudo snapper -c $config modify -d timeline -c timeline $old
  fi
  # delete old snapshot from backup device
  sudo btrfs subvolume delete "${dst}/${config}"/old
  # create a snapshot of the snapshot on backup device
  sudo btrfs subvolume snapshot -r "${dst}/${config}/snapshot" "${mnt}/backups/.snapshots/${server}-${config}-$(date +%Y%m%d-%H%M%S)"
done

sudo umount /mnt
sudo cryptsetup luksClose nvme
```

### Backup usage

```bash
sudo btrfs filesystem du -s ${dst}/../.snapshots/*
```