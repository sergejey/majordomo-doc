---
title: Raspberry Pi / Linux
weight: 10
---

### Option 1. Installation script

This installation method is the most preferred and is suitable for various Linux operating systems (Raspbian/Ubuntu).

To start the MajorDoMo service installation, run the following command in the terminal:

```bash
curl -s https://raw.githubusercontent.com/sergejey/majordomo-rpi-install/main/install.sh | bash && bash ~/majordomo-rpi-install/install.sh
```

During the installer's run, you will be prompted for various parameters, and the latest version of the platform will be installed.

[Learn more about the installation script](https://github.com/sergejey/majordomo-rpi-install).

### Option 2. Memory card image (Raspberry Pi)

This option may be the simplest, as it involves downloading and writing a prepared image to a memory card. Once the image has been written, simply insert the memory card and power on the Raspberry Pi -- after the operating system boots, the MajorDoMo platform will be ready for use.

The download link for the ready-made image and installation details are available on the [project page](https://connect.smartliving.ru/tasks/20.html).
