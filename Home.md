## 1. Host System Requirements

> **Linux Kernel tested on Host machine versions**

   | Linux Kernel | Host |
   | :--- | :--- |
   | 4.1.18 | `Ubuntu 16.04` |
   | 4.19.94 | `Ubuntu 18.04` |
   | 6.1.46 | `Ubuntu 22.04` |
> **Ensuring the git installed in host machine**  
 
    sudo apt-get install git
      
> **Create work directory** 
    
    mkdir -p calixto_workdir && cd calixto_workdir    

>[!Note]
>
>Select the required `LINUX-VERSION` variable from the table and use it in the repository clone commands. 

   | `LINUX-VERSION` |
   | :--- | 
   | 4.1.18 |
   | 4.19.94 |
   | 6.1.46 |
      
> **Clone Linux Sources**

    git clone -b {LINUX-VERSION} https://github.com/eaglelinuxplatform/calixto-ti-linux.git
      
> **Install toolchain and compiler**
   
    cd /opt
>
    wget https://bitbucket.org/calixtolinuxplatform/calixto-buildroot/downloads/gcc-linaro-arm-linux-gnueabihf-4.9-2014.09_linux.tar.xz
>
    tar -xvf gcc-linaro-arm-linux-gnueabihf-4.9-2014.09_linux.tar.xz

## 2. Toolchain Settings

> **Setting up toolchain and compiler for the build (For 4.1.18 & 4.19.94 Kernel)**

    export PATH=/opt/gcc-linaro-arm-linux-gnueabihf-4.9-2014.09_linux/bin:$PATH
>
    export ARCH=arm
>
    export CROSS_COMPILE=arm-linux-gnueabihf-

> **Setting up toolchain and compiler for the build (For 6.1.46 Kernel)**
   
    source <SDK_INSTALLED_DIR>environment-setup-cortexa8hf-neon-poky-linux-gnueabi

## 3. Build Kernel

> **Select the Kernel configuration**

>[!Note]
>
>Select the required `LINUX-DEFCONFIG` variable from the table and use it in the make command. 

   | `LINUX-DEFCONFIG` | Target MPU |
   | :--- | :--- | 
   | am335x_calixto_default_defconfig | AM335x |

>
    
    cd calixto_workdir/calixto-ti-linux
>
    make {LINUX-DEFCONFIG}
   
> **Initiate build process**
    
    make
 
## 4. Build Outputs

> **Kernel Image and DTB files are available on respective locations**
  
   | File | Location | Description |
   | :--- | :--- | :--- |
   | zImage| `arch/arm/boot/` | Kernel image |
   | am335x-calixto-nxt_256MB.dtb        | `arch/arm/boot/dts/` | dtb file for AM335x-VERSA-NXT-SOM, 256 RAM  |
   | am335x-calixto-nxt_512MB.dtb        | `arch/arm/boot/dts/` | dtb file for AM335x-VERSA-NXT-SOM, 512 RAM  |
   | am335x-calixto-nxt_1024MB.dtb       | `arch/arm/boot/dts/` | dtb file for AM335x-VERSA-NXT-SOM, 1024 RAM |
   | am335x-calixto-stamp-nxt_256MB.dtb  | `arch/arm/boot/dts/` | dtb file for AM335x-STAMP-NXT-SOM, 256 RAM  |
   | am335x-calixto-stamp-nxt_512MB.dtb  | `arch/arm/boot/dts/` | dtb file for AM335x-STAMP-NXT-SOM, 512 RAM  |
   | am335x-calixto-stamp-nxt_1024MB.dtb | `arch/arm/boot/dts/` | dtb file for AM335x-STAMP-NXT-SOM, 1024 RAM |
   | am335x-calixto-versa-pru_256MB.dtb  | `arch/arm/boot/dts/` | dtb file for AM335x-VERSA-PRU-SOM, 256 RAM  |
   | am335x-calixto-versa-pru_512MB.dtb  | `arch/arm/boot/dts/` | dtb file for AM335x-VERSA-PRU-SOM, 512 RAM  |
   | am335x-calixto-versa-pru_1024MB.dtb | `arch/arm/boot/dts/` | dtb file for AM335x-VERSA-PRU-SOM, 1024 RAM |

## 5. Modify the Linux Kernel

> **Use the Menuconfig tool to add or remove drivers from the kernel**
    
    make menuconfig

> **Modify the node details in the appropriate DTS file**
  
   | File | Location | Description |
   | :--- | :--- | :--- |
   | am335x-calixto-nxt_256MB.dts        | `arch/arm/boot/dts/` | dts file for AM335x-VERSA-NXT-SOM, 256 RAM  |
   | am335x-calixto-nxt_512MB.dts        | `arch/arm/boot/dts/` | dts file for AM335x-VERSA-NXT-SOM, 512 RAM  |
   | am335x-calixto-nxt_1024MB.dts       | `arch/arm/boot/dts/` | dts file for AM335x-VERSA-NXT-SOM, 1024 RAM |
   | am335x-calixto-stamp-nxt_256MB.dts  | `arch/arm/boot/dts/` | dts file for AM335x-STAMP-NXT-SOM, 256 RAM  |
   | am335x-calixto-stamp-nxt_512MB.dts  | `arch/arm/boot/dts/` | dts file for AM335x-STAMP-NXT-SOM, 512 RAM  |
   | am335x-calixto-stamp-nxt_1024MB.dts | `arch/arm/boot/dts/` | dts file for AM335x-STAMP-NXT-SOM, 1024 RAM |
   | am335x-calixto-versa-pru_256MB.dts  | `arch/arm/boot/dts/` | dts file for AM335x-VERSA-PRU-SOM, 256 RAM  |
   | am335x-calixto-versa-pru_512MB.dts  | `arch/arm/boot/dts/` | dts file for AM335x-VERSA-PRU-SOM, 512 RAM  |
   | am335x-calixto-versa-pru_1024MB.dts | `arch/arm/boot/dts/` | dts file for AM335x-VERSA-PRU-SOM, 1024 RAM |

  
