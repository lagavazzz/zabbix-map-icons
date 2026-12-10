# zabbix-map-icons
The Zabbix icon pack with modernized version of default Zabbix map icons and a script to quickly replace them.


# Zabbix map icons — flat redesign

These files are a drop-in replacement for `misc/images/` and `database/*/images.sql`.

I’ve written zabbix_import_map_icons.py, which uploads the new icons through the Zabbix API and replaces the existing images with the same names. 

How it works

**Matching:** each image is named after its file, without .png. Server_(64).png becomes Server_(64).<br/>
**Existing images:** the picture is replaced but the image ID stays the same. Maps and icon maps that use those icons keep working and show the new picture.<br/>
**Missing images:** they are created as new icons. Add --no-create to only replace.<br/>
**Source:** you can point it at the zip itself (it reads png_modern/ inside) or at any folder of PNGs.<br/>
**Login:** use an API token with --token (recommended) or --user/--password. The user must be a Super admin, because the 8.0 code only lets that user type create or update images. The token is sent the way 8.0 expects it, as an Authorization: Bearer header.<br/>
**Requirements:** Python 3.8 or newer, zabbix-utils library and nothing else to install.<br/>

Options worth knowing:

**--dry-run** shows what would be replaced or created without changing anything.<br/>
**--backup DIR** saves the current version of each image before replacing it. To roll back, run the script again with **--source DIR --no-create**. Later runs never overwrite files already in the backup folder, so the original versions are kept.<br/>
Images that are already identical are skipped, so running it twice is safe.<br/>
If a name exists as a background image rather than an icon, the script reports it and leaves it alone.<br/>
If one image in a batch fails, the others in that batch still go through, and each failure is listed at the end.<br/>

Typical use

```
./zabbix_import_map_icons.py --url https://zabbix.example.com --token "$ZABBIX_API_TOKEN" \
    --source zabbix_flat_map_icons.zip --dry-run
```
```
./zabbix_import_map_icons.py --url https://zabbix.example.com --token "$ZABBIX_API_TOKEN" \
    --source zabbix_flat_map_icons.zip --backup ./icons_backup
```

To also add the classic icons, run it with --source <folder>/png_classic pointing at a folder you’ve unzipped. Those names aren’t built into Zabbix, so they’ll be created as new icons.

Added an archive with Haloween icons 🎃


## Winter holidays edition ❄️

Added an archive with winter holidays icons, and a matching frontend theme for Zabbix 8.0.

**zabbix_winter_map_icons.zip** dresses the flat set for the season: a Santa hat on the server, a gift-box UPS, a fireplace firewall, candy-cane router antennas, string lights on switches and racks, and a snowman peeking out of the rack. File names, pixel sizes and image IDs are the same as the built-in icons, so it installs and rolls back with the same script:

```
./zabbix_import_map_icons.py --url https://zabbix.example.com --token "$ZABBIX_API_TOKEN" \
    --source zabbix_winter_map_icons.zip --backup ./icons_before_winter --skip-version-check
```

**zabbix_winter_theme_module.zip** is a frontend module, so nothing in Zabbix itself is edited. Copy the winter-holidays folder into ui/modules/, then go to Administration > General > Modules, click Scan directory and enable it. Dark themes become Silent Night, light themes become Frosty Morning, and you get string lights under the page header, a snow-capped logo, a tree, a snowman and gift boxes in the sidebar, and light snowfall (click the snowman to switch it off). Severity colours and the high-contrast themes are not changed. Disable the module after the holidays and everything is back.

Design previews:

![Dashboard with the winter theme](zabbix-winter-dashboard.png)

![Map with the winter icons](zabbix-winter-map.png)

![Winter icons](preview_winter_128.png)
