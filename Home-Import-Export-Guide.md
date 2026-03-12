HomeManager supports importing homes from and exporting homes to several popular home plugins.

## Permissions

| Permission | Description |
|------------|-------------|
| `homemanager.import` | Import homes from other plugins |
| `homemanager.export` | Export all homes to other formats |

## Supported Formats

| Format | Import | Export | Description |
|--------|--------|--------|-------------|
| `essentialsx` | :white_check_mark: | :white_check_mark: | EssentialsX home data |
| `ultimatehomes` | :white_check_mark: | :white_check_mark: | UltimateHomes home data |
| `sethome` | :white_check_mark: | :white_check_mark: | SetHome home data |
| `yaml` | :white_check_mark: | :white_check_mark: | Universal YAML backup format |

## Exporting Homes

### Command
```
/home export <format>
```

### Examples
```
/home export essentialsx
/home export ultimatehomes
/home export sethome
/home export yaml
```

### Export Locations

| Format | Default Export Path |
|--------|---------------------|
| EssentialsX | `plugins/HomeManager/exports/essentialsx/userdata/` |
| UltimateHomes | `plugins/HomeManager/exports/ultimatehomes/playerdata/` |
| SetHome | `plugins/HomeManager/exports/sethome/homes.yml` |
| YAML | `plugins/HomeManager/exports/yaml/homes-<timestamp>.yml` |

### Backup Files

When exporting, timestamped backup files are created:
- Original file: `userdata/<uuid>.yml`
- Backup: `userdata/<timestamp>-<uuid>.yml`

## Importing Homes

### Command
```
/home import <format>
```

### Import Behavior

- Existing homes are **preserved** (never overwritten)
- Duplicate home names get `_imported` suffix
  - Example: If `home` exists, imported becomes `home_imported`
- Import reads from the **default plugin location**

### Default Import Paths

| Format | Default Import Path |
|--------|---------------------|
| EssentialsX | `plugins/Essentials/userdata/` |
| UltimateHomes | `plugins/UltimateHomes/playerdata/` |
| SetHome | `plugins/SetHome/homes.yml` |

## Restoring Exports to Original Plugins

### EssentialsX

1. Stop the server
2. Navigate to `plugins/HomeManager/exports/essentialsx/userdata/`
3. Copy all `.yml` files
4. Paste into `plugins/Essentials/userdata/`
5. Start the server

### UltimateHomes

1. Stop the server
2. Navigate to `plugins/HomeManager/exports/ultimatehomes/playerdata/`
3. Copy all `.yml` files
4. Paste into `plugins/UltimateHomes/playerdata/`
5. Start the server

### SetHome

1. Stop the server
2. Navigate to `plugins/HomeManager/exports/sethome/`
3. Copy `homes.yml`
4. Paste into `plugins/SetHome/homes.yml`
5. Start the server

## Known Incompatibility Issues

### 1. Coordinate Precision Loss (UltimateHomes)

UltimateHomes stores coordinates as **integers** (block coordinates), while EssentialsX and SetHome use **doubles** (precise coordinates).

**Impact**: When exporting to UltimateHomes, fractional coordinates (e.g., `100.5`) will be truncated to integers (e.g., `100`).

**Recommendation**: If precise coordinates are important, export to EssentialsX format instead.

### 2. World Name vs UUID

HomeManager stores only world names, not UUIDs. If a world is renamed after homes are created, imports may fail to locate the world.

**Workaround**: Ensure worlds have consistent names before/after migration.

### 3. Yaw/Pitch NULL Values

Older HomeManager homes may have NULL yaw/pitch values (created before this update). These default to `0f` (facing south).

**Impact**: Players may face the wrong direction after teleporting to old homes.

## Configuration

Export settings can be configured in `config.yml`:

```yaml
export:
  # Directory to export homes to (relative to plugin data folder)
  directory: "exports"
```
