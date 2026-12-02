# Running RoamingHubCLI under systemd

How to install the roaming hub as a systemd service on a Linux machine:
published once, started at boot, restarted when it crashes, stopped with the
machine, and spoken to over SSH and its web interface rather than at a
console.

What the hub does when systemd starts it is what every node of WWCP_Node does,
and is explained under "Running under systemd" in
[`libs/WWCP_Node/README.md`](../libs/WWCP_Node/README.md). In short:

- **No prompt at the console.** Its command line is served over SSH alone.
- **`Type=notify`.** `systemctl start` returns once the hub listens, not merely
  once the process exists, and `systemctl status` shows where it listens.
- **A watchdog**, where the unit asks for one.
- **A log for the journal**, with a syslog priority on every line and no time
  or colour of its own.
- **Its files where systemd made room for them**: what it keeps - the
  configuration, the accounts, the OCPI peers, the keys of the roaming network
  operator, the certificates, the SSH host key - in `/var/lib/roaminghubcli`,
  its log files in `/var/log/roaminghubcli`.
- **The ports**, bound by the hub itself or handed over by a socket unit
  (step 4).

The hub opens no port of its own beside those of WWCP_Node: the web interface
with its JSON API, OCPI and the points of interest (2356), SSH (22356) and the
WebSocket port of the roaming partners (2357, off until the file switches it
on). All of them can be handed over by systemd.

Tried on Debian 13 with systemd 257, in a container with systemd as its init:
publishing, the unit, the start, SSH, `first-start.txt`, the journal, a reload,
the socket unit with all three ports, a restart that keeps the ports, an
update, and the removal.


## What you need

- A Linux machine with systemd, x64. Nothing of .NET needs to be installed
  there: the hub is published self-contained. It needs `libicu` (Debian 13:
  `libicu76`), as every .NET program does.
- The .NET 11 SDK and Node.js wherever you build it - on that machine, or on
  Windows or another Linux machine. The web interface is built with the hub.
- An SSH key of your own, to sign in to the hub's command line with.


## 1. Publish

From the repository root - on Windows as well, for Linux:

```
dotnet publish RoamingHubCLI --configuration Release --runtime linux-x64 --self-contained --output publish/roaminghubcli
```

Copy `publish/roaminghubcli` to the machine, as `/opt/roaminghubcli`, and make
the program executable - a copy from Windows loses the bit:

```
sudo mkdir -p /opt/roaminghubcli
sudo cp -r publish/roaminghubcli/. /opt/roaminghubcli/
sudo chmod +x /opt/roaminghubcli/RoamingHubCLI
```

`/opt/roaminghubcli` is only read. Under systemd nothing below it is written:
everything the hub keeps goes below `/var`.


## 2. Bring your SSH key

The hub lets in the key you give it at its first start, as `root`, its system
administrator:

```
sudo mkdir -p /etc/roaminghubcli
sudo cp ~/.ssh/id_ed25519.pub /etc/roaminghubcli/you.pub
```

Without a key of your own, one is made up at the first start, and its private
key has to be read from `/var/lib/roaminghubcli/first-start.txt` - see step 6.


## 3. Write the unit

`--systemd-unit` writes the unit instead of starting the hub, and starts it
with the rest of the command line - whatever you would have typed to start the
hub yourself:

```
/opt/roaminghubcli/RoamingHubCLI --systemd-unit --authorize-ssh-key root=/etc/roaminghubcli/you.pub | sudo tee /etc/systemd/system/roaminghubcli.service
```

What you might add to that command line:

| | |
|---|---|
| `--any` | the web interface and SSH on every address, not only on 127.0.0.1 - to reach the hub from another machine. Read "`--any` puts the sign-in on the network" in the [README](../README.md) first. |
| `--port <number>` | the web interface elsewhere than 2356; SSH follows, 20000 above it |
| `--https --port 443 --redirect-port 80` | the web interface over HTTPS, and plain HTTP redirected to it - with `--https-cert <file>` and `--https-key <file>` for a certificate of certbot's |

Paths on that command line are paths on the machine the unit is for. Write the
unit again whenever you change it.

Look at what was written before you start it:

- **The watchdog.** `# WatchdogSec=30s` is there but commented out. Without
  the `#`, systemd kills and restarts a hub that has not said it is alive for
  30 seconds.
- **No capability.** The hub's ports are above 1024 and need none. A port
  below 1024 on the command line - `--port 443`, `--redirect-port 80` - is
  granted `CAP_NET_BIND_SERVICE` in the unit, and only that one: the unit is
  written from the command line, not from `configuration.json`, so a port
  below 1024 that only the file names can not be opened, and the hub says so
  in the journal. The socket unit of step 4 needs no capability for any port.


## 4. The ports: the hub binds them, or systemd does

**a) Without a socket unit** the hub binds its ports itself when it starts.
Nothing more to do.

**b) With a socket unit** systemd holds the ports, and hands them over when it
starts the hub. They are open before the hub is, stay open while it restarts
- a client that connects meanwhile waits rather than being refused -, and a
port below 1024 wants no capability. `--systemd-socket` writes the unit, from
the same command line:

```
/opt/roaminghubcli/RoamingHubCLI --systemd-socket | sudo tee /etc/systemd/system/roaminghubcli.socket
```

It holds the web interface's port and SSH's. The WebSocket port of the roaming
partners is there too, commented out, because it is off until
`configuration.json` switches it on:

```
# The WebSocket port of the roaming partners, where "webSocketServer": { "enabled": true } switches it on:
#ListenStream=2357
```

Where you switch it on, take the `#` away from `ListenStream=2357`. Without an
address it listens on every address, as the hub does where the file names
none; a port the file puts elsewhere goes here as that port. The hub takes each
socket by its port and says so in the journal - `The WebSocket server of OCPI
accepts on the socket systemd handed over: [::]:2357 ('roaminghubcli.socket')`
-, and of a socket none of its listeners takes it says "systemd handed over the socket ..., and no listener of this roaming hub is on port ..." instead.


## 5. Start it

Without the socket unit:

```
sudo systemctl daemon-reload
sudo systemctl enable --now roaminghubcli
systemctl status roaminghubcli
```

With it:

```
sudo systemctl daemon-reload
sudo systemctl enable --now roaminghubcli.socket roaminghubcli.service
systemctl status roaminghubcli
```

`active (running)`, with a status line such as "Roaming hub on
http://127.0.0.1:2356/, command line on ssh://127.0.0.1:22356.", means it
listens. If it is `failed`, the reason is in the journal (step 7).


## 6. Sign in

Over SSH, with your key:

```
ssh -p 22356 root@127.0.0.1
```

`help` says what can be typed there; `quit` or Ctrl+D leaves, and the hub keeps
running. Only the command line is served: `ssh ... help`, a command on the
`ssh` line itself, is refused.

In the browser, `http://127.0.0.1:2356/` - from another machine only with
`--any`. The web interface asks for a password, and `root`'s was made up at the
first start. It is not in the journal, which the groups adm and
systemd-journal can read for months: it is in a file only the service can read.
Read it once, then delete it:

```
sudo cat /var/lib/roaminghubcli/first-start.txt
sudo rm /var/lib/roaminghubcli/first-start.txt
```

The first start also made the keys of the roaming network operator this hub
is, in `/var/lib/roaminghubcli/roamingNetworkOperator`. Keep a copy of them
where nobody else can read it: without its identity key, the keys of the
roaming networks it operates can never be replaced.


## 7. Follow it

```
journalctl -u roaminghubcli -f
journalctl -u roaminghubcli -p warning
```

The second shows only warnings and errors, since every line carries its
priority. The hub's own log files, one per UTC day, are in
`/var/log/roaminghubcli`; the traffic with the OCPI peers, where it is kept, in
`/var/lib/roaminghubcli` beside the configuration.


## Reloading

```
sudo systemctl reload roaminghubcli
```

reads the certificates, the connections and the accepted chains again and opens
the log file anew, without a restart: "Reloading: the log file, the
certificates, the connections and the accepted chains of this roaming hub." in
the journal, then "Reloaded.". Not the ports, and not who the hub is in OCPI -
that is read at the start only. Anything else needs `systemctl restart
roaminghubcli`, which with the socket unit keeps the ports open.


## Changing configuration.json

The file is the service's, in `/var/lib/roaminghubcli`, and belongs to the user
systemd made up for it (`DynamicUser=yes`). The web interface's Configuration
page writes it. Edited by hand, as root, keep its owner and its mode:

```
sudo systemctl stop roaminghubcli
sudoedit /var/lib/roaminghubcli/configuration.json
sudo systemctl start roaminghubcli
```

A new file written as root needs `sudo chown --reference=/var/lib/roaminghubcli
/var/lib/roaminghubcli/configuration.json` and `sudo chmod 600` on it, or the hub
can not read it.


## Updating

Publish anew, and replace the program while the service is stopped - with the
socket unit, stop that as well, or the next client that connects starts the
hub from a half-copied directory:

```
sudo systemctl stop roaminghubcli.socket roaminghubcli.service
sudo rm -rf /opt/roaminghubcli
sudo mkdir -p /opt/roaminghubcli
sudo cp -r publish/roaminghubcli/. /opt/roaminghubcli/
sudo chmod +x /opt/roaminghubcli/RoamingHubCLI
sudo systemctl start roaminghubcli.socket roaminghubcli.service
```

Without the socket unit, `roaminghubcli` alone in both. Everything the hub
keeps stays where it is, in `/var/lib/roaminghubcli` - its accounts, its OCPI
peers, the keys of its roaming network operator, its certificates, its
configuration and its SSH host key, so that no SSH client takes it for an
impostor afterwards.

A unit written before December 2026 lacks `Environment=HOME=...`, which the
unit now gives the hub, `/var/lib/roaminghubcli`. Without it .NET has no
home to ask for in a TLS handshake, and the hub presents no server certificate
at all: HTTPS and the encrypted port of the roaming partners end straight after
the client's first message.
Write the unit again, as in step 3, with the same command line, then
`sudo systemctl daemon-reload` before the start.


## Removing it

```
sudo systemctl disable --now roaminghubcli.socket roaminghubcli.service
sudo rm /etc/systemd/system/roaminghubcli.service /etc/systemd/system/roaminghubcli.socket
sudo systemctl daemon-reload
sudo rm -rf /opt/roaminghubcli /etc/roaminghubcli
```

`/var/lib/roaminghubcli` and `/var/log/roaminghubcli` are left, as systemd
leaves them. Delete them as well only if you are sure: the keys of the roaming
network operator, the accounts and the OCPI peers are in there.


## When something is wrong

| What the journal says | Why, and what to do |
|---|---|
| `Read-only file system` naming a path below `/opt/roaminghubcli` | Something tried to write next to the program. Fixed for the web interface and the JSON API (WWCP_Node), the points of interest (WWCP_POI) and DATEX II (WWCP_DatexII); anything else that does it is a bug, so please report it. |
| `status=1/FAILURE` straight after the start, and no restart | A command line or configuration it refuses, or a port somebody else holds. Exit codes 1 and 2 are not restarted, as starting again would change nothing. The line before says which. |
| `Watchdog timeout` | The hub did not say it was alive within `WatchdogSec=`. systemd kills it and starts it again. |
| `systemd handed over the socket ..., and no listener of this roaming hub is on port ...` | The socket unit holds a port the hub does not listen on - the partners' 2357 while `webSocketServer` is off, say. Comment it out again, or switch the port on. |
| The roaming partners can not connect, and `[warning ocpi partner tls] ... no server certificate` | The WebSocket port of the partners is unencrypted until the listener `ocpi` has a TLS server identity. Make one on the Certificates page; the port encrypts from the next start. |
| HTTPS: the browser says the connection was reset, and the journal warns of a handshake that failed | A unit written before `Environment=HOME=...` was in it - see "Updating": write the unit again. |
| A port below 1024 that can not be opened | That port is only in `configuration.json`, and the unit grants `CAP_NET_BIND_SERVICE` only for the ports of its command line. Put it on the command line and write the unit again, or hold it in the socket unit. |
