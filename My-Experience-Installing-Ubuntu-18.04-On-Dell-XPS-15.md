I was trying to install Ubuntu as a double boot to Windows 10 on my XPS 15 laptop. Right now, it is not successful, because I don't want to switch between the two SATA modes all the time, but also don't want to reinstall Windows on the AHCI mode. Here I summarize what I have done so far, with the problems I ran into. Almost all the issues I mention here has been addressed somewhere. There are many tutorials and trouble shoot forum about Ubuntu and XPS, but unfortunately I couldn't follow any one of them from beginning to the end. It has been stressful, so I'm writing down my personal experience here and hope it will be a help to some extend. 

1. Prepare a bootable USB using the online tutorial from Ubuntu. 

    https://tutorials.ubuntu.com/tutorial/tutorial-create-a-usb-stick-on-windows?_ga=2.149530230.1125195198.1559918402-613730165.1559918402#8 

1. Following the Ubuntu tutorial is my first try, but it is just Utopian and I have been running into various problem. Anyway, the original tutorial I was following is: 

    https://tutorials.ubuntu.com/tutorial/tutorial-install-ubuntu-desktop?_ga=2.149530230.1125195198.1559918402-613730165.1559918402#7 

1.  Issues I have experienced during installation:

    * XPS does not recognize the USB while booting, and went straight into starting Windows 10. 
    * After reading the USB, the Ubuntu installer is trying to install the system on the USB rather than the PC. 
    * SATA setting has to be on AHCI mode (originally on RAID On mode) to install and use Ubuntu, but after installation,
Windows can't boot anymore. 

1. My current status is that I have to set SATA on the RAID On mode to use Windows 10, but change it to AHCI mode to use Ubuntu. This is not an solution at all. However, at least I never have to reinstall a system during this whole process. 

1. List some of the online resources I've been looking at: 

    * https://www.dell.com/community/Linux-General/XPS15-Windows-won-t-boot-after-installing-Ubuntu-dual-boot/td-p/6223245

    * https://www.dell.com/community/XPS/HELP-Install-Ubuntu-Dual-Boot-switch-RAID-On-to-AHCI/td-p/5752914 
      
         I like the last comment from Alex on the above page. Seems like this the SATA issue has not been solved anywhere, and hopefully Dell can do something. 

    * https://gist.github.com/chenxiaolong/4beec93c464639a19ad82eeccc828c63

    * https://github.com/rcasero/doc/wiki/Ubuntu-linux-on-Dell-XPS-15-(9560)

    * https://medium.com/@peterpang_84917/personal-experience-of-installing-ubuntu-18-04-lts-on-xps-15-9570-3e53b6cfeefe 

    * https://github.com/JackHack96/dell-xps-9570-ubuntu-respin