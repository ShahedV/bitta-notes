```
# Delete the rogue interface connection and re-trigger libvirt:
 sudo nmcli connection delete virbr0 2>/dev/null
sudo ip link set virbr0 down 2>/dev/null
sudo ip link delete virbr0 type bridge 2>/dev/null
# Now start and autostart libvirt's default network:
sudo virsh net-start default
sudo virsh net-autostart default
# Launch VM:
sudo virsh start win11
```
