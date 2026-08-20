# kelixip — User Manual

kelixip is a scriptable SIP application server built on the Elixip SIP stack. It
serves one or more SIP domains, each routed to FSL scenario scripts, with
loadable **modules** (registrar, database auth, …) plugged in Kamailio-style.

> This is the **operator/user** manual.

## Table of contents

| Guide | What it covers |
|---|---|
| [Installation](Kelixip-Installation) | Prerequisites, RPM/deb install, FHS layout, the `kelixip` user, systemd, and the **full `config.toml` / `domains.toml` reference** |
| [Running](Kelixip-Running) | Pointing the server at its config, starting/stopping, first boot, logs |
| [Administration](Kelixip-Administration) | `kelictl` — every command, with examples |
| [REST API](Kelixip-REST-API) | The core REST control API and its auth boundary |
| [Modules](Kelixip-Modules) | The module system and the reference for each module |
| [Build](Build) | **Building the packages** — build-host toolchain (Erlang from EPEL, Elixir in `/opt/elixir`), the RPMs, install & verify |

> Installing a released package? Start at [Installation](Kelixip-Installation).
> Producing one from the sources — including how to set up an Alma Linux 9 build
> host — is [Build § Building the RPM packages](Build#building-the-rpm-packages-alma-linux-9).

## Modules

Each module is documented on its own page (like Kamailio's module docs):

| Module | Config lives in | Purpose |
|---|---|---|
| [registrar](Module-Registrar) | `domains.toml` | usrloc / contact store (REGISTER) |
| [auth_db](Module-Auth-DB) | `config.toml` | MariaDB/MySQL registrar authentication |
| radius_billing *(roadmap)* | `config.toml` | RADIUS billing |

See [Modules](Kelixip-Modules) for how modules are declared, loaded
and imported by scripts, and [module template](Module-Template) for the
page layout every module doc follows.
