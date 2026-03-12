# HomeManager

HomeManager is a Minecraft plugin for Paper/Purpur/Folia servers that lets players set, manage, and teleport to named home locations.

This wiki is aimed at **server administrators** handling installation and configuration, **developers and contributors** working with the codebase, and **debuggers** diagnosing issues at runtime.

## Wiki Pages

| Page | Audience |
|---|---|
| [Getting Started](Getting-Started) | Sysadmins - install and first-run setup |
| [Configuration](Configuration) | Sysadmins - full config reference |
| [Import/Export Guide](Home-Import-Export-Guide) | Sysadmins - migrating homes from other plugins |
| [Building from Source](Building) | Developers - build instructions |
| [Codebase](Codebase) | Developers - internal architecture and schema |

## Compatibility

| Requirement | Details |
|---|---|
| Server software | Paper, Purpur, or Folia 1.21+ |
| Java | 21 or later |
| Database | SQLite (built-in) or PostgreSQL (external) |

## Quick Setup

The simplest setup requires no configuration at all. Drop the JAR into `plugins/`, start the server, and the plugin is ready to use - it creates an SQLite database at `plugins/HomeManager/homes.db` automatically. SQLite is the recommended choice for most servers.

If you need centralized or more advanced storage (e.g. a multi-instance BungeeCord/Velocity network), the plugin can be pointed at a PostgreSQL server instead. See [Configuration](Configuration) for details.

## Commands

| Subcommand | Description |
|---|---|
| `/home create <name>` | Save current location as a named home |
| `/home list [page]` | List your homes with pagination |
| `/home teleport <name>` | Teleport to a saved home |
| `/home update <name>` | Overwrite a home with your current location |
| `/home delete <name>` | Delete a home |
| `/home import <format>` | Import homes from another plugin (operators) |
| `/home export <format>` | Export homes to a file (operators) |

## Permissions

| Node | Description | Default |
|---|---|---|
| `homemanager.home` | Base permission for home commands | All players |
| `homemanager.create` | Create new homes | All players |
| `homemanager.list` | List homes | All players |
| `homemanager.delete` | Delete a home | All players |
| `homemanager.update` | Overwrite a home's location | All players |
| `homemanager.teleport` | Teleport to a home | All players |
| `homemanager.import` | Import homes from another plugin | Operators only |
| `homemanager.export` | Export homes to a file | Operators only |

## Links

- **Source code**: <https://github.com/WinSMP/HomeManager>
- **Bug reports**: [GitHub Issues](https://github.com/WinSMP/HomeManager/issues)
- **Releases**: [GitHub Releases](https://github.com/WinSMP/HomeManager/releases)
