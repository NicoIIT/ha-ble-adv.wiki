# Problematic
In order to be able to work, this component needs to be able to send RAW Bluetooth LE Advertising messages, as most of the protocols used are **NOT** following BLE ADV standards:
* Service UUIDs used in improper ways, leading in merged messages
* Devices not supporting trailing AD Flag part (as implemented by Bluez)
* ...

As a consequence, the `Bluez` stack as exposed via `dbus` is not usable as such, nor is the [HA Bluetooth](https://www.home-assistant.io/integrations/bluetooth/) stack based on `Bluez`, and not allowing Advertising.

In order to bypass those limitations, the component is directly connecting to the Bluetooth HCI socket in order to be able to advertise RAW messages as well as listening to raw advertisements emitted by external controllers (Phone Apps, Physical remotes). In a docker container this is only possible if the container has an allowed access to the Bluetooth HCI Socket, which means:
* Container is running 'root' as user, or in 'privileged' mode
* Container is in network mode 'host'

This should be the case in a standard HA installation, but if you have a particular install (as I have) with a HA docker container in a dedicated docker network with restricted access behind a proxy such as nginx, and then not running in 'host' network, then it will not work.

# Solution
The solution is _simply_ to tunnel the communications with the Bluetooth HCI Socket to another docker container running root / host network via a Unix Socket on a docker volume mounted by both docker containers:

HA Container(non root, non network 'host') <-> Docker Volume <-> Tunnel Container(root, 'host' network) <-> Bluetooth HCI Socket

In fact, this is just a low cost `dbus`... The goal is only to have a workaround, the clean solution would be to have the Raw Advertising available in `bluez` via `dbus`.

# Implementation
We suppose here that you have a particular HA install and then you are familiar with Linux commands, Docker, Docker compose, ... If not then forget it.

In order to put in place this workaround, one will need to define the following:
1. Create a shared folder on the docker host, for what follows we will say it is `/data/shared_volume`
2. Download the `async_server.py` that you will find [here](https://gist.github.com/NicoIIT/95406ba2ea694da9b9d15cea16192092) and copy it in the shared folder `/data/shared_volume`
3. If your HA container is not running as 'root' user, modify the `chown` command in this file to set it with its user ID / Group ID
4. Define a new container that we will call 'tunnel_socket' in your docker compose, and start it:
```yaml
services:
  tunnel_socket:
    container_name: tunnel_socket
    image: python:3
    environment:
      - TUNNEL_SOCKET_FILE=/tunnel_socket/hci.sock
    volumes:
      - /data/shared_volume:/tunnel_socket
    entrypoint: ["python", "-u", "/tunnel_socket/async_server.py"]
    cap_add:
      - NET_ADMIN
    network_mode: host
    restart: unless-stopped

```
5. Modify you HA container by adding the same volume and environment variable, and restart it:
```yaml
    environment:
      - TUNNEL_SOCKET_FILE=/tunnel_socket/hci.sock
    volumes:
      - /data/shared_volume:/tunnel_socket
```
Enjoy !