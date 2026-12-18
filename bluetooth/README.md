# Bluetooth example

This example runs an Ubuntu container that uses the router's Bluetooth adapter. The router runs `bluetoothd`
(BlueZ), and the container talks to it over the router's D-Bus system bus, which container-manager mounts into the
container with the task option `host_dbus`. The container stays on the LAN bridge like any other.
It can be applied using config management, or the config management functions from the API.

## Requirements

* container-manager 2026-12-16-r0.1.7 or newer (the task option `host_dbus`).
* Feature license for container-management enabled.
* A Bluetooth adapter on the router (on the Xv: the USB adapter `hci0`).
* D-Bus and BlueZ on the router, enabled and running. They are not part of the standard router image: install
  `bluez-daemon` (it brings `dbus`, `libdbus`, `libical`, `bluez-libs`, `bluez-utils` and `bluez-utils-extra`) and
  the adapter's firmware (on the Xv: `rtl8761bu-firmware`), then:
  ```
  /etc/init.d/dbus enable && /etc/init.d/dbus start
  /etc/init.d/bluetoothd enable && /etc/init.d/bluetoothd start
  ```

## How it works

Bluetooth is not a network device, so it cannot be bridged into a container: `bluetoothd` uses Bluetooth sockets,
which the Linux kernel only allows in the router's own network namespace. D-Bus works from any namespace. With
`option host_dbus '1'`, container-manager mounts the router's `/run/dbus` read-only at `/run/dbus` in the container,
so programs in it reach the router's `bluetoothd` at D-Bus's default address, with no further setting. BlueZ's tools
and libraries all work this way: `bluetoothctl`, Blueman, Python's `bleak` and `dbus-python`.

## Remarks

* The example defines the Bluetooth container as the only container to be run. This is done by erasing the existing
  images, networks and tasks first (`reset_*` methods). Modify the example if this is not what you want.
* The container installs BlueZ's tools (`bluez`, `python3-dbus`) from Ubuntu's archive every time it starts, so it
  needs internet access and takes about a minute before it is ready. Without internet access the install fails and
  the container restarts again and again. For real use, build an image with the tools in it, and use a specific
  version tag instead of `:latest`.
* The container gets everything on the router's system bus. With only BlueZ on it (the standard case), that is all of
  the router's Bluetooth: adapter settings, all nearby devices with their addresses, connections, pairing and
  advertising. It shares them with anything else on the router that uses Bluetooth.
* D-Bus tells its clients apart by user id only: root in the container is root on the router's bus, and can, for
  example, monitor all of the bus's traffic. Use `host_dbus` only with images you trust, and run your programs in the
  container as an ordinary user where you can.
* The container must not run a D-Bus system bus or a `bluetoothd` of its own: its `/run/dbus` is the router's,
  read-only.
* Tools that open Bluetooth sockets themselves (`hcitool`, `hciconfig`, `btmon`, `btmgmt`) do not work in the
  container. Everything that goes through `bluetoothd` does.

## Installation

Make sure the router meets the requirements above. Upload the configuration to configuration management, and apply
to your router.

## Results

This starts the container `bluetooth_client` on the LAN bridge. Once BlueZ's tools are installed, it writes the
router's adapter state (`Powered: yes`) and the number of devices a 10 second scan found to the docker logs (stdout).

To see the output of docker logs, use the apps-logs route of the API. The name of the task is `bluetooth_client`.

Some messages in the logs are expected and harmless. During the install, the packages' setup messages (systemd,
tzdata and others), among them
`Failed to create directory or subvolume "/run/dbus/containers": Read-only file system`
(the router's `/run/dbus` is read-only in the container). From `bluetoothctl`, `Unable to open mgmt_socket` (it
cannot open Bluetooth sockets itself in the container, see the remarks).

With the network's `proto 'auto'`, Docker gives the container the first free address in the LAN's subnet; it does
not know the router's DHCP leases. Set `ip` in the task for a fixed address, or see container-manager's README for
`proto 'dhcp'`.

On the router, `docker exec -it bluetooth_client bash` gives a shell in the container. From there, for example:
```
bluetoothctl show
bluetoothctl --timeout 10 scan on
bluetoothctl devices
```
