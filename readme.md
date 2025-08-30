0. model PAFM00

1. get boot.img from 8ab277d34a17438f82eb25e9f342267d_android11.zip

2. boot.img --> dtb

```bash
extract-dtb -o ./ ../boot.img

Dumped 00_kernel, start=0 end=11261180
Dumped 01_dtbdump_Qualcomm_Technologies,_Inc._SDM845_v2.1_SoC.dtb, start=11261180 end=11681960
Dumped 02_dtbdump_Qualcomm_Technologies,_Inc._SDM845_v2.1_SoC.dtb, start=11681960 end=12103062
Dumped 03_dtbdump_I.'\c,>}.dtb, start=12103062 end=67108864
Extracted 3 appended dtbs + kernel to ./
```

3. dtb --> dtc

```bash
dtc -I dtb -O dts -o 01dts 01_dtbdump_Qualcomm_Technologies,_Inc._SDM845_v2.1_SoC.dtb 
dtc -I dtb -O dts -o 02dts 02_dtbdump_Qualcomm_Technologies,_Inc._SDM845_v2.1_SoC.dtb 
dtc -I dtb -O dts -o 03dts 03_dtbdump_I.\'\\c\,\>\}.dtb
```

