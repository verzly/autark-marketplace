# Obsidian CouchDB

Apache CouchDB server for the [Self-hosted LiveSync](https://github.com/vrtmrz/obsidian-livesync) community plugin in Obsidian. Everything stays in this app's folder, so no installer, admin rights or Docker is required.

## What it does

- **Setup** downloads the official Apache CouchDB 3.3.0 Windows MSI, checks its SHA256 and extracts it into `{app}/server` with `msiexec /a`. Nothing is installed globally and no Windows service is created.
- **Start** writes `server/etc/local.ini` from the app settings and runs CouchDB in the foreground. Autark stops every CouchDB and Erlang process that runs from the app folder.
- **Open** points at Fauxton, the bundled CouchDB web interface.

## Settings

| Setting | Default | Notes |
| --- | --- | --- |
| Port | `5984` | Local HTTP port. |
| Bind address | `127.0.0.1` | Local PC only. Use a private network or reverse-proxy address for phones. |
| Admin user | `obsidian` | CouchDB administrator and LiveSync username. |
| Admin password | empty | Required before Start. Stored in this app's `settings.json`. |
| Allowed CORS origins | `app://obsidian.md,capacitor://localhost,http://localhost` | Origins the Obsidian desktop and mobile apps need. |

The configuration is written on every Start, so stop the app, change a setting and start it again.

Generated configuration:

- Single-node CouchDB with databases in `server/data`.
- `require_valid_user = true` on both the clustered and authentication endpoints.
- CORS enabled with credentials, for the configured origins.
- `max_document_size = 50000000` and `max_http_request_size = 4294967296`, matching the LiveSync server setup.
- A random Erlang cookie in `server/etc/vm.args`, with epmd bound to `127.0.0.1`.

## Connect Obsidian

1. Install **Self-hosted LiveSync** in Obsidian.
2. Open its setup wizard and choose **CouchDB**.
3. Enter server URI `http://127.0.0.1:5984` (or your configured port), the Admin user and password, and a database name such as `obsidiannotes`.
4. Configure end-to-end encryption and its separate passphrase inside the plugin.
5. For another device, create a Setup URI on the first device and import it on the second one.

LiveSync creates the database on the first device when it does not exist. CORS is already configured for the Obsidian desktop and mobile apps. Phones cannot reach `127.0.0.1`, so use a private network such as Tailscale or an HTTPS reverse proxy; CouchDB itself serves plain HTTP and should not be exposed to the internet.

CouchDB does not need to run while Obsidian edits notes. LiveSync keeps changes locally and sends missing changes in both directions the next time both the app and LiveSync run. Editing the same note on two offline devices can create a sync conflict.

## Limits

This recipe pins CouchDB 3.3.0, the latest Windows build Apache publishes. It has no upstream update check because CouchDB is not distributed through GitHub releases or PyPI. Restoring CouchDB backups or deleting databases is left to Fauxton and the LiveSync plugin.

## License

Apache CouchDB is Apache-2.0 licensed. The manifest in this folder is MIT-licensed too.
