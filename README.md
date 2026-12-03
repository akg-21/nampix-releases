# Nampix

A local web development environment for **Windows and Linux**, a modern
replacement for XAMPP. One command sets up Apache or nginx, PHP (several
versions side by side), MariaDB and phpMyAdmin. nampix then creates your
projects with a local URL (`https://shop.test`), a trusted HTTPS certificate,
a database and the hosts file entry.

The same program also runs **live web servers** on Windows Server or Linux,
with real domains and free Let's Encrypt certificates that renew themselves.

- Apache or nginx, PHP 8.x (one version per project), MariaDB, phpMyAdmin
- Optional: Redis, PostgreSQL, Memcached, Mailpit (catches outgoing mail), Adminer
- A desktop app with buttons for everything, or the same features as commands
- Trusted local HTTPS with no browser warnings
- Clone a git repo and set it up in one step, including Node, Python, Go and other apps
- Starter rules and skills for AI coding tools (Claude Code, Cursor, Copilot, Codex, Windsurf, Gemini CLI)
- Share a project with your phone on the same Wi-Fi (`nampix lan shop on`)
- Live servers: public sites, Let's Encrypt, redirects, headers, www, HSTS, PHP settings and more per site
- Safe by default: everything is local only, downloads are checksum-verified,
  and a site change that fails the web server's config test is rolled back

## Download

Get the latest version from the **[Releases](https://github.com/akg-21/nampix-releases/releases/latest)** page:

| System | File |
|---|---|
| Windows 10/11 (64-bit) | `nampix-windows-amd64.exe` |
| Linux x86-64 | `nampix-linux-amd64` |
| Linux ARM64 (Raspberry Pi 4/5, ARM servers) | `nampix-linux-arm64` |

`SHA256SUMS.txt` lists each file's checksum.

## Install

### Windows with Scoop

With [Scoop](https://scoop.sh) installed:

```powershell
scoop bucket add nampix https://github.com/akg-21/nampix-releases
scoop install nampix
```

Scoop checks the download's SHA-256, puts `nampix` on your PATH, adds a
Nampix shortcut to the Start menu, and doesn't trigger the "Windows protected
your PC" prompt. Update with `scoop update nampix`.

### Windows (PowerShell)

```powershell
New-Item -ItemType Directory -Force "$env:LOCALAPPDATA\nampix" | Out-Null
Invoke-WebRequest https://github.com/akg-21/nampix-releases/releases/latest/download/nampix-windows-amd64.exe -OutFile "$env:LOCALAPPDATA\nampix\nampix.exe"
[Environment]::SetEnvironmentVariable("Path", [Environment]::GetEnvironmentVariable("Path", "User") + ";$env:LOCALAPPDATA\nampix", "User")
```

### Windows (Command Prompt)

```bat
if not exist "%LOCALAPPDATA%\nampix" mkdir "%LOCALAPPDATA%\nampix"
curl -fL -o "%LOCALAPPDATA%\nampix\nampix.exe" https://github.com/akg-21/nampix-releases/releases/latest/download/nampix-windows-amd64.exe
powershell -NoProfile -Command "[Environment]::SetEnvironmentVariable('Path', [Environment]::GetEnvironmentVariable('Path', 'User') + ';' + $env:LOCALAPPDATA + '\nampix', 'User')"
```

The last line adds the folder to your PATH. It calls PowerShell because cmd's
own `setx` can cut a long PATH short.

Open a new terminal (Command Prompt, PowerShell or Windows Terminal) and run
`nampix version`.

Windows may show "Windows protected your PC" the first time. Click
**More info**, then **Run anyway**.

### Linux

```sh
sudo curl -fL -o /usr/local/bin/nampix https://github.com/akg-21/nampix-releases/releases/latest/download/nampix-linux-amd64
sudo chmod +x /usr/local/bin/nampix
nampix version
```

On ARM, use `nampix-linux-arm64` instead.

## Quick start

Prefer windows and buttons? Run `nampix gui` (or double-click `nampix.exe` on
Windows). In the terminal:

```sh
nampix stack install      # pick the components; sensible defaults are pre-selected
nampix start
nampix new                # asks for a name, URL, HTTPS and a database
nampix list
nampix doctor             # checks everything, including the security settings
```

Clone an existing project:

```sh
nampix clone https://github.com/you/shop.git --branch develop
```

Other useful commands:

```sh
nampix https shop on      # trusted https://shop.test
nampix lan shop on        # open it from your phone on the same Wi-Fi
nampix stack add redis    # add Redis, PostgreSQL, Memcached, Mailpit or Adminer later
nampix stack web nginx    # switch between Apache and nginx
nampix php install 8.2    # another PHP version, per project
nampix help
```

## The desktop app

```sh
nampix gui
```

opens the control panel in its own window: start and stop services, create
or clone projects, change a project's URL, HTTPS, PHP version or database,
read logs, and add parts of the stack. On Windows you can also double-click
`nampix.exe`, or run `nampix gui --shortcut` once to add a **Nampix** shortcut
to the desktop and the Start menu. It uses Microsoft Edge or Chrome to draw
the window; without them it opens in your default browser.

## Rules and skills for AI coding tools

`nampix new` and `nampix clone` ask which AI coding tools you use and add an
`AGENTS.md` (plus small `CLAUDE.md` / `GEMINI.md` / Copilot pointer files and
a `nampix-local` skill) so the AI knows the project's URL, PHP version,
database and commands. Files that are already there are never replaced, and
the database password is never written.

```sh
nampix ai shop                  # what the project has; offers to add what's missing
nampix ai shop --tools claude,cursor --yes
nampix ai shop --refresh        # after changing the URL, PHP version or database
```

## Live servers

Install nampix on the server itself (Windows Server or Linux, same commands),
then:

```sh
nampix stack install                          # or `nampix init` to use the Apache/nginx already there
nampix server enable --email ops@example.com
nampix new --domain example.com --php 8.3     # or: nampix clone <repo> --domain example.com
```

Sites become public on ports 80 and 443 (opened in the firewall), while
phpMyAdmin, Adminer and the database keep answering the server only. Point the
domain's DNS at the server, and nampix checks that it reaches this server,
gets a Let's Encrypt certificate and renews it twice a day (systemd timer or
cron on Linux, Task Scheduler on Windows). The web server and database start
at boot.

```sh
nampix server                                       # sites, DNS and certificate status
nampix cert issue shop --staging                    # test certificate first, to avoid rate limits
nampix cert install shop --cert fullchain.pem --key privkey.pem   # a certificate you bought
nampix vhost shop set www to-www                    # example.com -> www.example.com
nampix vhost shop set hsts on
nampix vhost shop redirect add /old-page https://example.com/new-page
nampix vhost shop header add X-Robots-Tag noindex
nampix vhost shop php set upload_max_filesize 64M
nampix vhost shop proxy add /api 4000               # forward /api/ to a local app
nampix vhost shop custom --file extra.conf          # your own Apache or nginx directives
```

Every change is tested with the web server's own config test before it is
reloaded; if the test fails, the old files are put back.

## Updating

From version 0.15.0 on:

```sh
nampix update            # download, verify and install the newest release
nampix update --check    # only say whether there is one
```

It checks the new file against `SHA256SUMS.txt` and makes sure it runs
before replacing anything, so a failed update leaves the old version in
place. Your settings, projects, databases and installed servers are kept.
On Windows the desktop app can stay open; it also shows when a new version
is out and has an **Update now** button. On Linux, if nampix is in
`/usr/local/bin`, run `sudo nampix update`. Scoop installs update with
`scoop update nampix`.

Older versions, or by hand: run the download again over the old file (on
Windows, close the desktop app first).

```powershell
# Windows (PowerShell)
Invoke-WebRequest https://github.com/akg-21/nampix-releases/releases/latest/download/nampix-windows-amd64.exe -OutFile "$env:LOCALAPPDATA\nampix\nampix.exe"
```

```bat
:: Windows (Command Prompt)
curl -fL -o "%LOCALAPPDATA%\nampix\nampix.exe" https://github.com/akg-21/nampix-releases/releases/latest/download/nampix-windows-amd64.exe
```

```sh
# Linux
sudo curl -fL -o /usr/local/bin/nampix https://github.com/akg-21/nampix-releases/releases/latest/download/nampix-linux-amd64
```

On a Linux live server, run `nampix cert auto on` after updating so the
renewal task uses the new version too.

## Uninstall

```sh
nampix uninstall          # removes sites, hosts entries, the CA, firewall rules and scheduled tasks
nampix uninstall --purge  # also removes nampix's settings and saved passwords
```

Then delete `nampix.exe` (Windows) or `/usr/local/bin/nampix` (Linux). Your
project folders and databases are never deleted.

## License

nampix is free to use. See [LICENSE.txt](LICENSE.txt) and
[THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt).
