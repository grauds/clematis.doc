---
slug: proxmox-backup-scripts
title: Proxmox VE Chunked Backups Script
date: 2026-12-12
authors: [anton]
tags: [proxmox, maintenance]
---
## Proxmox VE Chunked Backups (30 GB) to SMB / Yandex Disk

Here is a setup which creates local backups in Proxmox VE, splits archives larger than 30 GB into chunks via 
`rclone chunker`, moves them to an SMB share (`//192.168.1.121/Backup`) synced with Yandex Disk, 
deletes local copies, and purges backups older than 30 days.

<!-- truncate -->

### Install Dependencies
```bash
sudo apt update && sudo apt install -y cifs-utils curl unzip
sudo -v ; curl https://rclone.org/install.sh | sudo bash
```

### Configure On-Demand SMB Mount
Create the mount point and credentials file:
```bash
sudo mkdir -p /mnt/smb-backup
sudo tee /etc/smb-backup.cred > /dev/null << 'EOF'
username=YOUR_USERNAME
password=YOUR_PASSWORD
EOF
sudo chmod 600 /etc/smb-backup.cred
```
Add the `x-systemd.automount` entry to `/etc/fstab` (mounts automatically on access, compatible with SMB 2.0, the share is Windows 7 VM host):
```text
//192.168.1.121/Backup /mnt/smb-backup cifs credentials=/etc/smb-backup.cred,iocharset=utf8,vers=2.0,nofail,x-systemd.automount,x-systemd.device-timeout=10,x-systemd.idle-timeout=300 0 0
```
Reload systemd and create the target directory:
```bash
sudo systemctl daemon-reload
sudo systemctl restart 'mnt-smb\x2dbackup.automount'
sudo mkdir -p /mnt/smb-backup/proxmox
```

### Configure `rclone` Chunker (30 GB)
Create `/root/.config/rclone/rclone.conf`:
```bash
sudo mkdir -p /root/.config/rclone
sudo tee /root/.config/rclone/rclone.conf > /dev/null << 'EOF'
[smb-30g]
type = chunker
remote = /mnt/smb-backup/proxmox
chunk_size = 30G
EOF
```

### Create the Proxmox `vzdump` Hook Script
Create `/usr/local/bin/vzdump-smb.pl`:
```bash
sudo tee /usr/local/bin/vzdump-smb.pl > /dev/null << 'EOF'
#!/usr/bin/perl -w

use strict;

print "HOOK: " . join(' ', @ARGV) . "\n";

my \$phase = shift;

if (\$phase eq 'job-init' ||
    \(phase eq 'job-start' \vert{}\vert{}\)phase eq 'job-end' ||
    \(phase eq 'job-abort' \vert{}\vert{}\)phase eq 'backup-start' ||
    \(phase eq 'backup-end' \vert{}\vert{}\)phase eq 'backup-abort' ||
    \(phase eq 'log-end' \vert{}\vert{}\)phase eq 'pre-stop' ||
    \(phase eq 'pre-restart' \vert{}\vert{}\)phase eq 'post-restart') {

    my \$mode       = shift // '';
    my vmid = shift // ENV{VMID} // 'unknown';
    my logfile = ENV{LOGFILE};
    my \$rclone     = "/usr/bin/rclone --config /root/.config/rclone/rclone.conf";
    my \$target_dir = "/mnt/smb-backup/proxmox";

    if (\$phase eq 'log-end') {
        my \$ready = 0;
        for (1..6) {
            if (-d \$target_dir && -w \(target_dir) {\)ready = 1;
                last;
            }
            sleep 10;
        }

        die "HOOK-SMB ERROR: Share \$target_dir is not accessible. Local backup kept.\n"
            unless \$ready;

        my tarfile = ENV{TARFILE};
        if (!\(tarfile &&\)logfile && \(logfile =~ /^(.+)\.log\)/) {
            my \$prefix = \$1;
            for my \$ext ('vma.zst', 'vma.gz', 'vma.lzo', 'vma', 'tar.zst', 'tar.gz', 'tar.lzo', 'tar') {
                if (-f "prefix.ext") {
                    \$tarfile = "prefix.ext";
                    last;
                }
            }
        }

        if (\(tarfile && -f\)tarfile) {
            print "HOOK-SMB: Moving archive tarfile for VM vmid to SMB share (30G chunks)...\n";
            my \$cmd = "rclone move 'tarfile' smb-30g: --retries=5 --stats=30s";
            system(\$cmd) == 0
                or die "HOOK-SMB ERROR: Failed to move \$tarfile. Local backup kept.\n";

            my $notesfile = "\$tarfile.notes";
            if (-f $notesfile) {
                system("\$rclone move '$notesfile' smb-30g: --retries=3");
            }
        } else {
            warn "HOOK-SMB WARNING: Archive file not found for log \$logfile\n";
        }

        if (\(logfile && -f\)logfile) {
            print "HOOK-SMB: Moving log file \$logfile...\n";
            system("rclone move 'logfile' smb-30g: --retries=3");
        }

        print "HOOK-SMB: Deleting backups older than 30 days from \$target_dir...\n";
        system("\$rclone delete smb-30g: --min-age 30d");
        print "HOOK-SMB: Done.\n";
    }

} else {
    die "got unknown phase '\$phase'\n";
}

exit(0);
EOF

sudo chmod +x /usr/local/bin/vzdump-smb.pl
```
Register the hook script in `/etc/vzdump.conf`:
```bash
echo "script: /usr/local/bin/vzdump-smb.pl" | sudo tee -a /etc/vzdump.conf
```

## Proxmox Web UI Backup Job Settings
* Select a local storage (e.g., `local`) as a temporary staging buffer.
* Set `Keep Last: 1`.
* Use `Snapshot` (especially if backing up the SMB host VM `192.168.1.121` itself).

## Create the Interactive Restore Script
Create `/usr/local/bin/restore-from-smb.sh`:
```bash
sudo tee /usr/local/bin/restore-from-smb.sh > /dev/null << 'EOF'
#!/bin/bash

set -e

RCLONE="/usr/bin/rclone --config /root/.config/rclone/rclone.conf"
REMOTE="smb-30g:"
MOUNT_DIR="/mnt/smb-backup/proxmox"
DUMP_DIR="/var/lib/vz/dump"

if [[ \$EUID -ne 0 ]]; then
   echo "Error: Run this script with sudo (sudo restore-from-smb.sh)"
   exit 1
fi

echo "Checking SMB share availability..."
if [ ! -d "\$MOUNT_DIR" ]; then
    echo "Error: Share \$MOUNT_DIR is not accessible. Check if VM 192.168.1.121 is running."
    exit 1
fi

echo "Fetching backup list from \$REMOTE ..."
mapfile -t BACKUPS < <(\$RCLONE lsf "\$REMOTE" --filter "- *.notes" --filter "+ vzdump-*.{vma,tar}*" --filter "- *" | sort)

if [ \${#BACKUPS[@]} -eq 0 ]; then
    echo "No backups found in \$REMOTE"
    exit 0
fi

echo ""
echo "Available backups (chunked files are shown as single archives):"
echo "----------------------------------------------------------------"
for i in "\${!BACKUPS[@]}"; do
    SIZE=(RCLONE size "\$REMOTE\({BACKUPS[\)i]}" --json | grep -o '"bytes":[0-9]*' | cut -d: -f2)
    SIZE_HR=\$(numfmt --to=iec-i --suffix=B "\(SIZE" 2>/dev/null \vert{}\vert{} echo "\){SIZE}B")
    printf "%2d) %-55s (%s)\n" ((i+1)) "{BACKUPS[\(i]}" "\)SIZE_HR"
done
echo "----------------------------------------------------------------"
echo ""

read -p "Enter backup number to copy to Proxmox (or 0 to cancel): " CHOICE

if [[ "\(CHOICE" == "0" \vert{}\vert{} -z "\)CHOICE" ]]; then
    echo "Cancelled."
    exit 0
fi

if ! [[ "\$CHOICE" =~ ^[0-9]+\( ]] \vert{}\vert{} [ "\)CHOICE" -lt 1 ] || [ "CHOICE" -gt {#BACKUPS[@]} ]; then
    echo "Invalid selection."
    exit 1
fi

SELECTED="\({BACKUPS[\)((CHOICE-1))]}"

echo ""
echo "Copying and reassembling 'SELECTED' into DUMP_DIR ..."
\$RCLONE copy "\$REMOTESELECTED" "DUMP_DIR/" --progress

if \$RCLONE lsf "REMOTESELECTED.notes" >/dev/null 2>&1; then
    \$RCLONE copy "\$REMOTESELECTED.notes" "DUMP_DIR/"
fi

echo ""
echo "Done! File is ready in \(DUMP_DIR/\)SELECTED"
echo "Now open Proxmox Web UI -> Storage 'local' -> Backups -> Select the archive -> Click 'Restore'."
echo "Note: Remember to delete the archive from 'local' after restoring to free up disk space."
EOF

sudo chmod +x /usr/local/bin/restore-from-smb.sh
```

### Restore Procedure
* Ensure all `.rclone_chunk.*` parts are downloaded locally on `192.168.1.121` by Yandex Disk.
* Run `sudo restore-from-smb.sh` on the Proxmox host and select the backup number, see an example below:
```bash
anton@ZION:~$ sudo restore-from-smb.sh
[sudo] password for anton: 
Checking SMB share availability...
Fetching backup list from smb-30g: ...

Available backups (chunked files are shown as single archives):
----------------------------------------------------------------
 1) vzdump-lxc-104-2026_12_12-15_24_21.tar.zst              (883MiB)
----------------------------------------------------------------

Enter backup number to copy to Proxmox (or 0 to cancel): 1

Copying and reassembling 'vzdump-lxc-104-2026_12_12-15_24_21.tar.zst' into /var/lib/vz/dump ...
Transferred:      882.618 MiB / 882.618 MiB, 100%, 126.088 MiB/s, ETA 0s
Transferred:            1 / 1, 100%
Elapsed time:         7.4s

Done! File is ready in /var/lib/vz/dump/vzdump-lxc-104-2026_12_12-15_24_21.tar.zst
Now open Proxmox Web UI -> Storage 'local' -> Backups -> Select the archive -> Click 'Restore'.
Note: Remember to delete the archive from 'local' after restoring to free up disk space.
```
* In the Proxmox Web UI, go to **local → Backups**, select the reassembled archive, and click **Restore**.
* Delete the temporary archive from `local` once the restore finishes.

## Troubleshooting & Log Checks

### Check Proxmox Backup & Hook Logs
* Go to **Datacenter** (or the node **ZION**) -> **Tasks** at the bottom panel -> double-click the `Backup` task. Look for lines prefixed with `HOOK-SMB:`.
* Recent task logs:
```bash
sudo grep -rn "HOOK-SMB" /var/log/pve/tasks/
```
* Remote logs stored on the SMB share: Every completed backup also moves its `.log` file to `/mnt/smb-backup/proxmox/`.

### SMB Mount Issues (`No such device` / `Permission denied`)
Check kernel CIFS/SMB errors (shows protocol version mismatches or `STATUS_LOGON_FAILURE`):
```bash
sudo dmesg -T | grep -iE 'cifs|smb' | tail -n 20
```
Check systemd automount unit status:
```bash
sudo systemctl status 'mnt-smb\x2dbackup.automount'
sudo journalctl -u 'mnt-smb\x2dbackup.*' -n 30 --no-pager
```
Force-reload automount after editing `/etc/fstab` or `/etc/smb-backup.cred`:
```bash
sudo systemctl daemon-reload
sudo systemctl restart 'mnt-smb\x2dbackup.automount'
sudo ls -lh /mnt/smb-backup/proxmox/
```
#### Common causes

  * `Dialect not supported` -> change `vers=` in `/etc/fstab` (`vers=2.0` or `vers=1.0`).
  * `STATUS_LOGON_FAILURE` -> verify no spaces around `=` in `/etc/smb-backup.cred`, ensure the Windows user has a non-empty password, and use the local profile folder name (`C:\Users\<Name>`) rather than a Microsoft account email.
  * Target VM `192.168.1.121` was powered off or rebooting during backup -> the hook script waits up to 60 seconds (`6 x 10s`); if it still times out, the backup remains safely in `/var/lib/vz/dump/`.

### Verify `rclone` Chunking & Cleanup Rules
List reassembled logical backups (shows full archive sizes regardless of 30 GB splits):
```bash
sudo rclone --config /root/.config/rclone/rclone.conf ls smb-30g:
```
List physical chunk files on the SMB share (verifies `.rclone_chunk.001`, `.002` splits for >30 GB archives):
```bash
sudo ls -lh /mnt/smb-backup/proxmox/
```
Dry-run the 30-day retention cleanup (lists what would be deleted without removing anything):
```bash
sudo rclone --config /root/.config/rclone/rclone.conf delete smb-30g: --min-age 30d --dry-run
```

### Local Staging Disk Full (`/var/lib/vz/dump/`)
If a network drop or VM shutdown interrupted a transfer, `rclone move` leaves the archive intact locally. Check for leftover files:
```bash
sudo ls -lh /var/lib/vz/dump/
```
Once `192.168.1.121` is back online, manually push any leftover files to the SMB share:
```bash
sudo rclone --config /root/.config/rclone/rclone.conf move /var/lib/vz/dump/ smb-30g: --progress
```

