### Some people have had performance issues on AMD GPUs that have been fixed by doing one of the following:

***

Forcibly tell the amdgpu driver that it should be running at PCIe 3.0 speeds (8 GT/s) instead of reducing speed to PCIe 1.1 speeds (2.5 GT/s). The following should force PCIe 3.0 speed. Depending on your distribution you may need to update your initramfs or these module parameters may need to be added in a different way. Check if you're getting 8 GT/s using `sudo lspci -vv`.

* Create a file named:
 `/etc/modprobe.d/amd-pcie-fix.conf`
 with the following content:
 `options amdgpu pcie_gen_cap=0x40000`

***

Adding enviroment variables (can be added to `/etc/environment`)

* Add `RADV_PERFTEST=nosam` as an environment variable to disable SAM in the RADV driver

* Add `RADV_PERFTEST=dmashaders` to allow upload shaders to invisible VRAM for non-resizable BAR systems (available on Mesa >= 23.1)

* Add `MESA_VK_DEVICE_SELECT=vid:did` where "vid:did" is the vendor and device ids of the GPU (ex. 1002:67DF for an RX 480) to force Vulkan to select that card.