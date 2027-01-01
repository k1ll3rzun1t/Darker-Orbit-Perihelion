# Hosting a server

**Just want friends in your world, from your own PC?** [PRIVATE-SERVER.md](PRIVATE-SERVER.md) takes you through it step by step.

Three ways to let others join your world. All need the game's server running on your computer, and **Let other players join** turned on (main menu, Play, Multiplayer on a profile).

| Way | Who can join | What it takes | Can players see your home address? |
|---|---|---|---|
| Home network | People in your home | Nothing | Not a concern |
| Open port | Anybody | Your router passes port 3444 to your computer | **Yes** |
| Behind Cloudflare | Anybody | A domain of your own and a free Cloudflare account | No |

Players add your server under Multiplayer, by its address: `192.168.1.20` at home, your internet address with an open port, or your own name such as `play.example.org`. No port is needed unless you changed it.

A name can also be used with an open port: point it at your internet address, with Cloudflare's proxy off ("DNS only"). It is nicer to give out, but it hides nothing.

## A dedicated server on Ubuntu

For a machine that only hosts: no screen needed, and no art or sound on it. You need Ubuntu on a 64-bit Intel or AMD processor, and an account on it that may use `sudo`. Everything on the server is done over SSH.

In what follows, `you@192.168.0.50` is your name on the server and its address at home.

### 1. Copy it to the server, from your own PC

Download `dorr-server.tar.gz` from [its page](https://github.com/k1ll3rzun1t/Darker-Orbit-Perihelion/releases/tag/server-v0.9.2). In the folder it is in:

```
scp dorr-server.tar.gz you@192.168.0.50:
```

(Windows says it does not know `ssh` or `scp`? Git for Windows brings both: `& "C:\Program Files\Git\usr\bin\ssh.exe"` and `scp.exe` beside it, in PowerShell.)

### 2. Install it, on the server

```
ssh you@192.168.0.50
tar -xzf dorr-server.tar.gz
bash dorr-server/install.sh
```

It fetches its own Node from nodejs.org and checks it, installs the few packages it runs on, and starts the server now and with the machine. It asks for your password, for that last part. On Ubuntu 22.04 and older it also builds its database module, and installs Ubuntu's compiler for that if there is none. It ends with "It runs, and waits for you to create its world."

### 3. Create its world

The installer ends by printing the server's address and a **set-up code**. To see the code again: `cat ~/dorr-data/dashboard-setup-code`.

1. On a PC in the same home, open the game's launcher and choose **Server dashboard**.
2. Under **Server**, choose **Another address...**, type the server's address and press **Connect**.
3. Type the set-up code, and choose a username and a password. From then on you log in with those.

Then it asks for the server's name, a password if you want one, the difficulty, the server's age, how many AI pilots there are and which premade clans. **Every other setting** has all the rest. Press **Create the world**, and it is ready in under a minute. The name can be changed later, at the top of **Server settings**; who may join and how many, under **Players**, **Who may join**.

- Until you do, players who find the server see that it is under construction.
- **The server's age and its premade clans are settled there.** Everything else can be changed later, on **World settings** and **Players**.

| Server age | The AI pilots at the start |
|---|---|
| Young | Beginners and pilots on their way up. A few are Full Elite, none is Ultra Full Elite. |
| Growing | About a third are Full Elite, a handful Ultra Full Elite. |
| Mid | Most are Full Elite, a few Ultra Full Elite. |
| Mature | Three in four are Full Elite, one in four Ultra Full Elite. |
| Old | Over half are Ultra Full Elite. Half of those are bored and seldom online. |

You play on it like everyone else: from your own game, under Multiplayer, with your account and a new pilot.

The first time you connect, the dashboard shows the server's **key**. It is the same as the one in what the server said when it started, and under **Overview**. If it later says that the key has changed and you did not set the server up anew, do not log in.

**From outside your home:** set **Server settings**, **Open this dashboard from** to **Anywhere**, and use a long password. It is then all that stands between the internet and your server's dashboard.

**Without the game, or if you cannot connect:** through SSH. Leave this open in a terminal on your PC, and open `http://localhost:3300/admin` in its browser:

```
ssh -L 3300:localhost:3300 you@192.168.0.50
```

### 4. Let players in

1. In your router, pass **TCP 3444** on to the server's home address (or use Cloudflare instead, below).
2. If Ubuntu's firewall is on: `sudo ufw allow 3444/tcp`.

### Run it from the command line

Log in with `ssh you@192.168.0.50`. The dashboard has a button for nearly all of this: restart, stop, save, backups, going back to one, a new world. A stopped server has no page, so starting it is done here.

| To | Type |
|---|---|
| See whether it runs, and what memory it uses | `systemctl status dorr` (q to leave) |
| Follow what it says | `sudo journalctl -u dorr -f` (Ctrl+C to leave) |
| Read its last 100 lines | `sudo journalctl -u dorr -n 100 --no-pager` |
| Stop it (it saves its world first) | `sudo systemctl stop dorr` |
| Start it | `sudo systemctl start dorr` |
| Restart it | `sudo systemctl restart dorr`, or on the page under **Overview**, where players can be given 1 to 60 minutes' notice, with a countdown on their screens |
| Not start it with the machine, or do so again | `sudo systemctl disable dorr`, `sudo systemctl enable dorr` |
| See which version runs | `curl -s http://localhost:3300/api/ping` |
| Tell the players something (on the page under **Overview**, **Say to everyone**, it can also be an announcement that stays, or one with a countdown) | `curl -s -X POST -H "Authorization: Bearer $(cat ~/dorr-data/dashboard-token)" -H 'Content-Type: application/json' -d '{"text":"Restart in five minutes"}' http://localhost:3300/api/admin/say` |
| Start, plan, change or end an event | On the page under **Events** |
| Forgot the dashboard's login | `rm ~/dorr-data/dashboard-login.json`, then open the page: it asks for a new one |
| See the room its data takes | `du -sh ~/dorr-data` |

```bash
# What went wrong today
sudo journalctl -u dorr --since today --no-pager | grep -iE 'error|could not'
# Everything about its players
curl -s -H "Authorization: Bearer $(cat ~/dorr-data/dashboard-token)" http://localhost:3300/api/admin/players | python3 -m json.tool
# The ports it has open
sudo ss -ltnp | grep -E ':(3300|3443|3444) '
```

`dashboard-token` is the command line's way past the dashboard's login. Only your user on the server can read it. Give it to nobody.

**Change a setting without the dashboard:**

```bash
nano ~/dorr-data/server-settings.json
python3 -m json.tool ~/dorr-data/server-settings.json > /dev/null && echo fine
sudo systemctl restart dorr
```

Restart it only if the second line says "fine". With a mistake in the file, the server ignores all of it and starts without a world. The names are the small ones under each setting on the dashboard's **Server settings**: `moderation.bots` is `"bots"` inside `"moderation"`.

**Copies of the worlds**

One is made each day, and the last seven are kept. The dashboard makes one, and puts a world back, under **Backups and reset**. That puts back the world alone; the accounts and the settings are put back from here.

To make one here, with the server running:

```bash
curl -s -X POST -H "Authorization: Bearer $(cat ~/dorr-data/dashboard-token)" -H 'Content-Type: application/json' -d '{}' http://localhost:3300/api/admin/backups/now
```

To put one back, list them first:

```bash
cd ~/dorr-server
~/.dorr/node-v26.15.1/bin/node server/tools/restore_backup.js --db ~/dorr-data
```

Then stop the server and name the one you want, as the list has it. Without `--go` it only says what it would do:

```bash
sudo systemctl stop dorr
~/.dorr/node-v26.15.1/bin/node server/tools/restore_backup.js "2026-12-28 14.17" --db ~/dorr-data --go
sudo systemctl start dorr
```

What was there before is kept in `~/dorr-data/before-restore`.

**Update it:** copy the new package over as in step 1, then:

```bash
sudo systemctl stop dorr
mv dorr-server dorr-server-$(date +%F-%H%M)
tar -xzf dorr-server.tar.gz
bash dorr-server/install.sh
```

- **A DLC** is put in again after each update, in the version made for it (below).
- **Worlds, accounts and settings** are in `~/dorr-data`, apart from the program. An update does not touch them. Keep a copy on another machine now and then.
- **`~/dorr-data/compiled`** is no data: the game's code as Node compiled it (17 MB), so that starts and joining take less. The server makes it by itself and makes it again after an update. It may be
  deleted while the server is stopped, and needs no copy.
- **Never start an older version on newer data.** Go back by putting back a copy.

**Put in a DLC:** it is a small file of its own, `darker-orbit-perihelion-expansion-<version>.tar.gz`. Download the one for your version from [Releases](https://github.com/k1ll3rzun1t/Darker-Orbit-Perihelion/releases). Copy it over as in step 1, then:

```bash
tar -xzf darker-orbit-perihelion-expansion-*.tar.gz -C dorr-server/server
sudo systemctl restart dorr
```

A world that plays with a DLC does not start while the server has it not, or has the one for another version. The dashboard then says which is missing. You can also turn it off for the world there, under **World settings**: what players have from it is kept.

**Start over with a new world:** on the dashboard, **Backups and reset**, **Reset the world**. Or here: `bash new-world.sh` in `dorr-server`. Then create it as in step 3. The old one is kept in `~/dorr-data/before-new-world`, and the page can go back to it. Accounts and settings stay.

**A world made before 30 December 2026** has AI pilots whose kills do not match its age. If it is from before 28 December, their experience, honour and Galaxy Gates do not match their gear either. To put that right, once: **Backups and reset**, **Correct the AI pilots**. Or here: `bash correct-pilots.sh` in `dorr-server`. The players' own pilots stay as they are. The world as it was is kept in `~/dorr-data/before-correction`, and the page can go back to it.

**Take it off the machine**, its data left where it is:

```bash
sudo systemctl disable --now dorr
sudo rm /etc/systemd/system/dorr.service
sudo systemctl daemon-reload
```

## With an open port

1. In your router, give the server's computer a fixed address on your home network.
2. In the router's port forwarding, pass **TCP 3444** on to that address, port 3444. Nothing else is needed for a game server.
3. On Ubuntu with its firewall on: `sudo ufw allow 3444/tcp`. On Windows, allow Node.js when it asks.
4. Give players your internet address, or a name that leads to it.

Try it from outside your home, such as a phone's hotspot: many routers do not let you reach your own internet address from inside.

- **Your internet address can change** when the router restarts, unless your provider gives you a fixed one. A name that follows it (dynamic DNS) saves telling everybody the new one.
- **If the router's own internet address is not the one a website shows you**, your provider shares one address between homes, and an open port cannot work. Behind Cloudflare does.
- **Never pass on** the port you open the game on yourself (3000 and the like).

## Behind Cloudflare

Your computer makes a connection out to Cloudflare, and players come in by it. No port is opened, your home address stays hidden, and attacks reach Cloudflare before they reach you. The game's own encryption goes through it, so Cloudflare cannot read what players write or do. It does see who connects, when, and how much is sent.

**You need** a domain on Cloudflare. It is the only thing that costs money.

### 1. Make the tunnel

1. In Cloudflare's dashboard: **Networking > Tunnels > Create a tunnel**. Give it a name and pick your system.
2. Run the command it shows on the computer the server runs on. It installs Cloudflare's program, cloudflared, as a service. Keep that command to yourself: whoever has it can stand in for your server.
3. Wait until the tunnel shows as healthy.

### 2. Give it a name

In the tunnel, **Routes > Add route > Published application**:

- Subdomain and domain: what players will type, such as `play.example.org`. Use one level only (`play.example.org`, not `eu.play.example.org`).
- Service URL: `http://127.0.0.1:3444`

It says http because the way from cloudflared to the game stays inside your computer. The game's encryption is inside it all the same.

### 3. Tell the server

1. Admin page (`/admin`), **Server settings**, **Joining**: turn on **Behind Cloudflare**, and save.
2. If your server is public, enter `play.example.org` as its **Address** (Multiplayer on the profile). Without it, it is not put on the public list, so that your home address does not end up there.
3. Restart the server: the page has a button for it once you have saved.
4. If you had passed port 3444 on in your router, take that away again.

At home nothing changes: the server's home address still opens its dashboard, and players in your home can still join by it.

The Multiplayer page of the profile says "Your tunnel works" once somebody has come in by it.

### If players cannot join

- **"Not answering":** the tunnel is not running, or its service URL is not `http://127.0.0.1:3444`.
- **Bot Fight Mode must be off** (Security > Settings, Bot traffic). The game is not a browser, and Cloudflare would turn it away.
- **WebSockets must be on** (Network page).
- Open `https://play.example.org` in a browser. A line saying that this is a server of the game means the tunnel is fine.
- An attacker who knew your home address from before still knows it. Ask your internet provider for a new one.

**Never** lead a tunnel to the port you open the game on yourself (3000 and the like): that one is yours alone. The server refuses what comes that way.

## What your players need

The same version of the game as your server, on Windows or Linux. The server list tells them when the two differ, and the game says when there is a newer one.

- **DLCs.** What your world plays with is on for everybody on it. The server list shows it, "Plays with Expansion" for example. Somebody who has not got it can join all the same. If you set that players must have a DLC, the list says "Needs Expansion": somebody who has turned it off in their main menu is asked to turn it on before they join, and somebody who has not got it has to install it first.
- **Rules.** The game's own rules are shown when it is installed (on Linux, when it is first opened) and when an account is made. Yours can go into the server's description, which players see before they join. Whether bots and macros are allowed is yours to say (**Server settings**, **Rules for players**, **Bots and macros**), and the server list shows it. You can mute, kick and ban on the dashboard, under Players.
- **You are responsible for your server:** who may join, what is written there, and what you do with what you can see of your players.
