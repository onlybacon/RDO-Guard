# rdo-guard
I wrote the code in this project with help from an AI assistant (Claude, by Anthropic). I designed the features, directed every change, and tested and tuned the results on my own setup (Arch Linux, Steam/Proton). Review the code before you rely on it. Bug reports and improvements are welcome.

A peer firewall for **Red Dead Online on Linux**. Run solo or friends-only public lobbies, and kick out modders and griefers. rdo-guard shows a live table of every player your game is talking to, flags suspicious traffic, and blocks the players you choose, or the obvious attackers automatically, with `nftables`.

It never touches the game itself. No injection, no memory access, and no game files. It only decides which network packets your computer accepts.

RDO traffic is encrypted; we can't be certain which username matches an IP address; we can only see the IP addresses sending traffic. This firewall uses an algorithm to determine who is cheating; it's not 100% accurate. AI is great for finding patterns, and that's what this firewall does. From what I can tell, blocking a cheater's connection will not completely stop them from affecting your gameplay, but it does have unpredictable game-altering effects. I believe that when one connection is blocked, that same traffic may still reach you through another peer or through a Rockstar relay. It does, however, break their game, and that's good enough for me. If you have any improvements or suggestions, please share them here; we can work on this together. 

## Features

- **Three modes:**
  - **Solo:** no other players can connect to you.
  - **Friends:** only IPs in your friends list can connect.
  - **Open:** everyone can, except the players you ban.
- **Live player table (`watch`).** Every peer is listed with its traffic and packet size compared with its own normal. Each player gets a colour flag:
  - **SPIKE** (red): traffic flood
  - **HIGH** (yellow): unusually high traffic
  - **BIG** (blue): unusually large packets
  - **SPAWN** (white on red): a traffic jump plus much larger packets, the typical sign of spawned objects, impossible models or teleporting
  - **NEW** (cyan): just joined
  - **ROCKSTAR** (green): a Rockstar server
- **One-key bans:** pick a player with the arrow keys and press Enter to ban, or `n` to ban with a name. `u` undoes it.
- **Careful auto-ban (optional).** It only fires when everything lines up:
  - a sustained, one-sided flood or spawn burst, judged against that player's own normal
  - never against relays, Rockstar servers, friends or players you've unbanned
  - limited per session, with a cooldown
- **Timed bans:** default 60 minutes, auto-bans 10 minutes.
- **Never blocks Rockstar/Take-Two servers** (AS46555), so logins and matchmaking keep working.
- **Session logs** in `~/rdo-guard/sessions` for tuning the auto-ban settings, and `rdo-guard report` for bug reports.
- **Nothing permanent:** rules live only in memory. A reboot or `rdo-guard off` puts everything back to normal.
- **Split-tunnel VPN support:** it can apply rules inside a VPN's network namespace too (see below).

## Requirements

- Linux with **nftables** (`nft`), **tcpdump**, **gawk**, **iproute2** and **sudo**
  - Arch: `sudo pacman -S --needed nftables tcpdump gawk iproute2`
- Red Dead Online through Steam/Proton. Peer traffic uses UDP port 6672.
- IPv4 only.

## Installation

```bash
install -Dm755 rdo-guard ~/.local/bin/rdo-guard
```

Make sure `~/.local/bin` is on your `PATH`. Commands that change the firewall ask for your password through `sudo`.

## Usage

```bash
rdo-guard solo            # nobody can connect to you
rdo-guard friends         # only the IPs in your friends file
rdo-guard open            # everyone, except banned players
rdo-guard watch           # live player table (recommended while playing)
rdo-guard off             # remove all rules
```

| Command | What it does |
|---|---|
| `rdo-guard ban IP\|#\|spike [MIN] [NAME]` | Ban a player: by IP, by the `#` number from `watch`, or `spike` for the top flagged player |
| `rdo-guard unban IP` / `unban all` | Lift a ban early |
| `rdo-guard bans` | Current bans, time left and packets dropped |
| `rdo-guard suspects` | Recent flagged players with their `#` and IP |
| `rdo-guard add IP [NOTE]` | Add a friend's IP to `~/.config/rdo-guard/friends` |
| `rdo-guard status` | Show the active firewall rules |
| `rdo-guard log` | Recent activity and errors |
| `rdo-guard report` | Save a bug report to `~/rdo-guard-report.txt` |

**Keys in `watch`:**

| Key | Action |
|---|---|
| ↑/↓ | Select a player |
| Enter | Ban |
| n | Ban with a name |
| u | Unban |
| s | Change the sort (near you / traffic / packet size) |
| a | Turn auto-ban on or off |
| q | Quit |

Switching modes clears all bans.

## Configuration

**Friends file:** `~/.config/rdo-guard/friends` holds one IPv4 address per line. Anything after the address is a comment.

**Auto-ban settings:** `~/rdo-guard/config` is created on first use. It holds plain `KEY=number` lines, each explained in the file. Changes apply the next time you start `watch`. The main ones:

| Setting | Default | Meaning |
|---|---|---|
| `AUTO_BAN` | 1 | Auto-ban is on when `watch` starts |
| `AUTO_STREAK` / `AUTO_STREAK_MAX` | 5 / 20 | A player must be red this many refreshes in a row (3 s each), but not longer than the max |
| `AUTO_RATIO` | 5 | ...at this many times their own normal traffic |
| `AUTO_ONE_SIDED_PCT` | 50 | ...with your traffic to them at most this % of theirs (real fights are two-way) |
| `AUTO_MINUTES` / `AUTO_MAX` / `AUTO_COOLDOWN` | 10 / 3 / 60 | Ban length, bans per session, seconds between auto-bans |
| `AUTO_SPAWN`, `SPAWN_*` | on | Auto-ban on the spawn signature (traffic jump plus bigger packets) |

Start with the defaults, review your session logs, then tighten or relax the settings.

**Split-tunnel VPNs:** some VPN clients run Steam in a separate network namespace with its own firewall. One example is AirVPN's `cuckoo -r steam`. Tell rdo-guard the namespace's name so it applies its rules there too. The easiest way is to set it once, near the top of the script:

```bash
NETNS_NAME=${RDO_NETNS-aircuckoo}
```

Or pass it for a single run: `sudo RDO_NETNS=aircuckoo rdo-guard watch`. rdo-guard re-checks every few seconds and restores its rules if the VPN rebuilds the namespace.

## How it works

Red Dead Online sessions are peer-to-peer over UDP 6672. rdo-guard:
- puts its own `inet rdoguard` table in nftables, with sets for friends and timed bans
- watches that port with `tcpdump`
- learns each peer's normal traffic and packet size, then compares every 3-second window against it

Bans drop packets in both directions, so your game stops talking to that player.

## Disclaimer

This is an unofficial tool, not affiliated with Rockstar Games or Take-Two. It only filters your own network traffic, but use it at your own risk and check Rockstar's terms yourself. Blocking peers can also make sessions less stable. If something misbehaves, `rdo-guard off`, or a reboot, removes every rule.

## License

Free software under the **GNU General Public License v3.0** (GPL-3.0). See [LICENSE](LICENSE). You may use, study, change and share it for any purpose. Modified versions you share must also be GPL-3.0, with their source.
