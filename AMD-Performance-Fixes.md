A number of people have had performance issues, particularly with AMD RX 6000 series GPUs, that have been fixed by doing the following:

* Create a file named `/etc/modprobe.d/amd-pcie-fix.conf` with the following content:
`options amdgpu pcie_gen_cap=0x40000`
 This will forcibly tell the amdgpu driver that it should be running at PCIe 3.0 speeds (8 GT/s) instead of reducing speed to PCIe 1.1 speeds (2.5 GT/s). Depending on your distribution, you may also need to update your initramfs or these module parameters may need to be added in a different way.

* Add `RADV_PERFTEST=nosam` as an environment variable to disable SAM in the RADV driver