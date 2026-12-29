# How to host a private server

A private server is your own world with other players in it. It is on no public list: only people you give the address to can find it. You can also ask for a password, or let in only the usernames you choose.

This guide is for hosting from the game itself, on Windows or Linux. Others can play while your game is open. For a server that is always on, see the last part.

## 1. What you need

- The game, installed on your computer and on every player's. All must have the same version. Windows and Linux players can be on the same server.
- An account for each player who joins. They make one in the main menu: **Log in** in its top right corner, then **Create account**. You do not need one to host.
- About 60 MB of free memory for each player.

## 2. Make the world and open it to players

1. In the main menu, press **Play**, then **New Profile**.
2. On the **World** step, turn on **Let other players join**.
3. Fill in the **Name**, the **Password** and **Most players**. Leave **Public** off: that keeps it private.
4. To let in only certain people, turn on **Invited players only** and type their usernames.
5. Finish the steps. The world opens to others when you play it.

For a world you already have: press **Play**, then **Multiplayer** beside your profile. Turn on the same switch and press **Save**.

The first time, Windows asks whether **Node.js** may use the network. Press **Allow**. That program is the game's server. On Linux with a firewall on: `sudo ufw allow 3444/tcp`.

## 3. Let players reach it

Players in your home:

1. On your computer, open PowerShell and type `ipconfig`.
2. Your home address is beside **IPv4 Address**, such as `192.168.1.20`. On Linux, type `hostname -I` instead: it is the first one. Give them that.

Players outside your home:

1. In your router's port forwarding, pass **TCP 3444** on to your computer's home address, port 3444. Pass on no other port.
2. Look up your internet address: search the web for "what is my IP". Give players that.
3. Try it from outside, such as on a phone's hotspot. Many routers do not let you reach your own internet address from inside.

Everybody you give your internet address to can see it. To keep it hidden, put the server behind Cloudflare: [HOSTING.md](HOSTING.md) has the steps. That needs a domain of your own.

## 4. What your players do

1. In the main menu, press **Log in** in the top right corner.
2. Press **Multiplayer**. Under **Add a server**, type the address you gave them and press **Add**. No port is needed.
3. Press **Join**, and type the password if there is one.

Each player starts with a new pilot in your world. Their other pilots and worlds are not touched.

## 5. Run it

Open the game's launcher and choose **Server dashboard**. Or, while the game is open, go to this address in your browser, on the computer that hosts:

http://localhost:3717/admin

The first time, choose a username and a password for it. They have nothing to do with your game account. It locks after half an hour without use, unless you tick **Stay logged in on this computer**.

- **Overview:** how the server is doing and what needs a look. Save the world, restart it, or stop the server. A restart can wait 1 to 60 minutes: every player then sees a countdown, with your reason if you write one. Under **Say to everyone** you send everybody a message, or an announcement: an event, maintenance or a warning, shown for a moment, until you take it down, or with a countdown.
- **Events:** start an event now or plan one: any of the calendar's, a bonus on what pilots earn, or a hunt for an alien you choose. You say how long it lasts, whether it repeats, its rules, its prize, a gift for everybody who plays, and what the players are told. Events of the calendar can be changed, called off, or ended early.
- **Players:** who is here, and their reports. You can kick, mute or ban somebody, and say who may join.
- **World settings:** the world's rates and rules.
- **Server settings:** the server itself. To let a friend help, add their username to **Admins from elsewhere**, under **Admins and accounts**. They need an authenticator on their account.
- **Bots and macros:** not allowed unless you say so. Under **Server settings**, **Rules for players**, set **Bots and macros** to **Allowed**. Players then see "Bots allowed" in the server list.
- **DLCs:** what your world plays with is on for everybody on it. A DLC you turn off in the main menu, by a click on its icon, is off in your world too, for as long as you leave it off. Nothing anybody has from it is lost. A DLC is installed apart from the game, and again with each new version of it.
- **Backups and reset:** make a backup, go back to an earlier world, or start a new one. The world of now is always kept. A profile's own world is reset in the game's menu instead: delete it, and make another.

Closing the game closes the server. The world is saved first, and players can come back when you open it again.

You are responsible for your server: who may join, and what is written there.

## 6. If somebody cannot join

- **The server is "Not answering":** your game must be open, and you must be playing that world. Another profile closes it.
- **It works at home but not from outside:** check the port in your router. If the internet address your router shows is not the one a website shows you, your provider shares one address between homes, and an open port cannot work.
- **It stopped working after some days:** your internet address or your computer's home address may have changed. Look both up again, and give your computer a fixed home address in the router.
- **It says the versions differ:** install the same version on both computers.
- **Nobody can join at all:** in Windows, search for "Allow an app through Windows Firewall" and allow Node.js. On Linux, see step 2 above.

## 7. A server that is always on

That takes a machine with Ubuntu. [HOSTING.md](HOSTING.md) takes you through it.
