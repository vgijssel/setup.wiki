## Setup Server

1. Add **SSH - Provisioner Ed25519** SSH Key to 1Password and store in private Vault.
1. Install Raspberry Pi Imager https://www.raspberrypi.com/software/
1. Select Ubuntu Server 22.10 64-bit and flash to sd card.
1. Use the Raspberry Pi Imager to set parts of the configuration already including public key **SSH - Provisioner Ed25519** 

    ![image](https://github.com/mvgijssel/setup/assets/6029816/10abc419-84f1-4c7b-8ed1-0276a7742425)

1. Flash the sd card and put into Raspberry Pi
1. Update hostname and ip using Unifi:
    - ip: 192.168.1.31
    - hostname: provisioner
1. Run provision `SETUP_ENV=prod bazel run //provisioner:provision`

## Setup Teleport

1. SSH into the provisioner `ssh ubuntu@192.168.1.31`
1. Create the `teleport-admin` user `sudo tctl users add teleport-admin --roles=editor,access --logins=ubuntu`
1. Setup password and MFA following the prompt

## Setup BuildBuddy

1. Login to the provisioner `tsh ssh ubuntu@provisioner`
1. Create buildbuddy teleport user `tctl users add --roles access buildbuddy`
1. Setup password and MFA following the prompt
1. Create identity file expiring after 90 days `tctl auth sign -o identity --user buildbuddy  --format file --ttl 2160h`
1. Copy the content of the `identity` file
1. Remove the `identity` file
1. Navigate to https://app.buildbuddy.io/settings/org/secrets and create `TELEPORT_BUILDBUDDY_IDENTITY` with the file content

## Setup Telegraf

1. Navigate to https://app.logz.io/#/dashboard/send-your-data/prometheus-sources/telegraf-sysmetrics
1. Copy `outputs.http plug-in` section 
1. On the provisioner create `/etc/telegraf/telegraf.d/logz_output.conf` with the copied content
1. Run `systemctl restart telegraf`