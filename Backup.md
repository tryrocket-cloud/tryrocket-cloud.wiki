# Hetzner StorageBox

Introduction

https://docs.hetzner.com/de/robot/storage-box

## Setup

1. Create backup folder on StorageBox under `tryrocket.cloud/<your-app-name>` with root account

    ```sh
    ssh -p23 uXXXXX@uXXXXX.your-storagebox.de
    mkdir -p tryrocket.cloud/<your-app-name>
    ```

2. Create subaccount on Hetztner UI https://robot.hetzner.com/storage

3. Add ssh key to subaccount

    ```sh
    ssh-copy-id -p 23 -s uXXXXXX-sub1@uXXXXXX.your-storagebox.de
    ```

4. Add storagebox to `.ssh/config`

    ```sh
    Host storagebox
        User uXXXXXX-sub1
        HostName uXXXXXX.your-storagebox.de
        IdentityFile ~/.ssh/id_ed25519
        Port 23
    ```

5. Test conncection

    ```sh
    ssh storagebox
    ```