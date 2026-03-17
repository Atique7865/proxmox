# Proxmox VM Template Setup Guide

A step-by-step guide to prepare a VM for full cloning as a Proxmox template.

---

## 1. Create the VM in Proxmox

```bash
# On Proxmox host — create VM (adjust as needed)
qm create 9000 \
  --name "ubuntu-template" \
  --memory 2048 \
  --cores 2 \
  --net0 virtio,bridge=vmbr0 \
  --scsihw virtio-scsi-pci \
  --scsi0 local-lvm:32 \
  --ide2 local:iso/ubuntu-22.04.iso,media=cdrom \
  --boot order=ide2 \
  --ostype l26 \
  --agent enabled=1
```

---

## 2. Install OS & Update System (Inside the VM)

```bash
# Update and upgrade packages
sudo apt update && sudo apt upgrade -y

# Install essential tools
sudo apt install -y curl wget vim git net-tools unzip
```

---

## 3. Install QEMU Guest Agent (Inside the VM)

Required for Proxmox to communicate with the VM (IP reporting, graceful shutdown, etc.)

```bash
sudo apt install -y qemu-guest-agent
sudo systemctl enable qemu-guest-agent
sudo systemctl start qemu-guest-agent
```

---

## 4. Install Cloud-Init (Optional but Recommended)

Allows automatic configuration of hostname, user, SSH keys, and network on clone.

```bash
sudo apt install -y cloud-init

# Add cloud-init drive from Proxmox host side (run on Proxmox host)
qm set 9000 --ide2 local-lvm:cloudinit
qm set 9000 --boot order=scsi0
qm set 9000 --serial0 socket --vga serial0
```

---

## 5. Clean Up the VM (Inside the VM)

> ⚠️ This ensures each clone gets a unique identity.

```bash
# Remove SSH host keys (regenerated on first boot)
sudo rm -f /etc/ssh/ssh_host_*

# Clear machine-id (new ID generated on first boot)
sudo truncate -s 0 /etc/machine-id
sudo rm -f /var/lib/dbus/machine-id
sudo ln -s /etc/machine-id /var/lib/dbus/machine-id

# Clean apt cache
sudo apt clean
sudo apt autoremove -y

# Clear shell history
sudo truncate -s 0 /var/log/wtmp
sudo truncate -s 0 /var/log/btmp
history -c && history -w

# Remove temporary files
sudo rm -rf /tmp/* /var/tmp/*

# Reset cloud-init state (if installed)
sudo cloud-init clean --logs
```

---

## 6. Disable Swap (Optional for Cloud Environments)

```bash
sudo swapoff -a
sudo sed -i '/swap/d' /etc/fstab
```

---

## 7. Configure Network for DHCP (Inside the VM)

```bash
# For netplan (Ubuntu 20.04+)
cat <<EOF | sudo tee /etc/netplan/00-installer-config.yaml
network:
  version: 2
  ethernets:
    ens18:
      dhcp4: true
EOF

sudo netplan apply
```

---

## 8. Shut Down the VM (Inside the VM)

```bash
sudo shutdown -h now
```

---

## 9. Convert VM to Template (On Proxmox Host)

```bash
# Convert the VM to a template
qm template 9000
```

---

## 10. Full Clone from Template (On Proxmox Host)

```bash
# Full clone to a new VM with ID 100
qm clone 9000 100 \
  --name "my-new-vm" \
  --full \
  --storage local-lvm

# (Optional) Set cloud-init user/password/SSH key
qm set 100 --ciuser ubuntu
qm set 100 --cipassword "YourSecurePassword"
qm set 100 --sshkeys ~/.ssh/id_rsa.pub
qm set 100 --ipconfig0 ip=dhcp

# Regenerate cloud-init image and start
qm cloudinit update 100
qm start 100
```

---

## 11. Useful Verification Commands (On Proxmox Host)

```bash
# List all VMs and templates
qm list

# Check VM config
qm config 9000

# View VM status
qm status 9000

# Check guest agent is responding
qm guest cmd 100 ping
```

---

## Quick Reference Checklist

| Step | Task | Done |
|------|------|------|
| 1 | Create VM | ☐ |
| 2 | Install OS + updates | ☐ |
| 3 | Install qemu-guest-agent | ☐ |
| 4 | Install cloud-init | ☐ |
| 5 | Clean up (SSH keys, machine-id, history) | ☐ |
| 6 | Disable swap (optional) | ☐ |
| 7 | Set network to DHCP | ☐ |
| 8 | Shutdown VM | ☐ |
| 9 | Convert to template (`qm template`) | ☐ |
| 10 | Full clone (`qm clone --full`) | ☐ |

---

## Notes

- VM ID `9000` is used as the template ID — change to suit your environment.
- Always **shutdown** the VM before converting to a template.
- **Do not skip** the machine-id and SSH host key cleanup — clones will conflict otherwise.
- Cloud-init is strongly recommended for dynamic environments (homelab, staging, production).
