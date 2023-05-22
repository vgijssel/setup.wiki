1. Install Raspberry Pi Imager https://www.raspberrypi.com/software/
2. Select Ubuntu Server 22.10 64-bit and flash to sd card.
3. Use the Raspberry Pi Imager to set parts of the configuration already

    ![image](https://github.com/mvgijssel/setup/assets/6029816/10abc419-84f1-4c7b-8ed1-0276a7742425)

4. Flash the sd card and put into Raspberry Pi
5. Update hostname and ip using Unifi:
    - ip: 192.168.1.31
    - hostname: provisioner
6. Run provision `SETUP_ENV=prod bazel run //provisioner:provision`
7. ...