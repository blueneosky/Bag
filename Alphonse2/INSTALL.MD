# INSTALLING (with Podman)

## Déployement

### Setup access to modem device

From your podman account
```bash
sudo usermod -aG dialout $USER$
# or from a sudoers
sudo usermod -aG dialout <your_podman_account>
```

Logout from podman account and login again if any shell was started with this account !

Login to your podman account with (for podman with systemd)
```bash
sudo machinectl shell podman-account@

#controller que le gestionnaire est à jour avec le group ajouté
id
systemd-run --user --wait --pipe /usr/bin/id

#si 'dialout' est absent de systemd-run, exécuter
loginctl terminate-user "$USER"
# ou reboot
```

### Identify your modem device
Should by an `/dev/ttyUSB0` or `/dev/ttyACM0` or something like that
But prefer using id ref like `/dev/serial/by-id/usb-xxx_Modem_[...]`.

Test the link
```bash
#preparation - build image
podman build --jobs 3 --tag localhost/alphonse-listener:latest --file src/Alphonse.Listener/Dockerfile

#find your device
ls -la /dev/serial/by-id

#adapt '--device' argument with modem device path
podman run --rm -it \
  --device /dev/serial/by-id/usb-Conexant_USB_Modem_[...] \
  --group-add keep-groups \
  localhost/alphonse-listener:latest
```

If success (`podman run` will show the usage of the device), keep it for latter config.
During dev, you can change `device` of `alphonse-listener` section in `compose.yaml`.
You can use 'by-id' name for the left part and the real device name ('ttyXXX') for the right part. Don't remove `:rwm` at the end.


### Create conf & secrets

```bash
mkdir -p ~/.config/alphonse
chmod 700 ~/.config/alphonse
touch ~/.config/alphonse/Alphonse.db
#or copy your db backup
chmod 600 ~/.config/alphonse/*

mkdir -p ~/.local/share/alphonse
tr -d '\n' < /proc/sys/kernel/random/uuid > ~/.local/share/alphonse/listener-user-pass.txt
tr -d '\n' < /proc/sys/kernel/random/uuid > ~/.local/share/alphonse/webapi-jwt-secret-key.txt
chmod 700 ~/.local/share/alphonse
chmod 600 ~/.local/share/alphonse/*
```

### Run with rootless Quadlet

Build the images from the repository root:
```bash
podman build --jobs 3 --tag localhost/alphonse-listener:latest --file src/Alphonse.Listener/Dockerfile src/Alphonse.Listener
podman build --jobs 3 --tag localhost/alphonse-webapi:latest --file src/Alphonse.WebApi/Dockerfile src/Alphonse.WebApi
```

Note: the Quadlets mount the secret files created above directly, read-only, under `/run/secrets`; you do not need to import them into Podman's secret store.

Copy the Quadlet files into the rootless user's systemd directory. Before starting, update the modem path in `quadlet/alphonse-listener.container` to match the device found under `/dev/serial/by-id`.
```bash
mkdir -p ~/.config/containers/systemd
cp quadlet/*.container quadlet/*.network ~/.config/containers/systemd/

# change the device id and name => AddDevice
editor ~/.config/containers/systemd/alphonse-listener.container

systemctl --user daemon-reload
systemctl --user start alphonse-webapi.service alphonse-listener.service

#checkout logs for any issues
journalctl --user -u alphonse-webapi.service  # or alphonse-listener.service
```

Quadlet starts these services with the user's systemd manager. To have them start at boot without an interactive login, enable lingering for the user (if not already done):
```bash
sudo loginctl enable-linger "$USER"
```


## Dev

podman build --tag alphonse-listener:dev --file src/Alphonse.Listener/Dockerfile

podman build --tag alphonse-webapi:dev --file src/Alphonse.WebApi/Dockerfile


# INSTALLING (on host - old way, not maintened)

We give some predfined directories.
Do what you want - more a  remainder for me and my config

We suggest:
- `/usr/local/lib/alpsonse` as base path for all products 
- `/var/lib/alphonse` as path for data

Alphonse.WebApi
---------------

We suggest to use a dedicated user `alphonse` for the WebApi
```bash
sudo adduser --disabled-password  --quiet --system \
        --home /var/lib/alphonse --gecos "Alphonse Phone Pick-up" \
        --group alphonse

```

Got to `src/Alphonse.WebApi`
```bash
cd src/Alphonse.WebApi
```

Check/modify configuration file `webapi.config`

Then build/publish, deploy/install, configure
```bash
./install.sh
```

Finaly, start de daemon :
```bash
sudo systemctl start alphonse.webapi.kestrel.service
#get the status
sudo systemctl status  alphonse.webapi.kestrel.service
```

Alphonse.Listener
-----------------

Got to `src/Alphonse.Listener`
```bash
cd src/Alphonse.Listener
```

Then build/publish, deploy/install, configure
```bash
./install.sh
```

Please check and update these file if you change path:
- `${alphonse_config_path}`
- `${alphonse_service_path}`

Finaly, start de daemon :
```bash
sudo systemctl start ${alphonse_service_name}
#get the status
sudo systemctl status  ${alphonse_service_name}
```