# Hindsight

Windows x86_64, Docker-free Hindsight API using Python 3.12, ONNX embeddings, FlashRank and embedded PostgreSQL/pgvector via pg0. No CUDA or PyTorch is required by this recipe. The embedded database is intended for local development, not a production deployment.

## Setup

1. Install Hindsight in Autark. Autark installs app-local Python and uv, creates `venv`, and installs Hindsight API Slim 1.3.0, FlashRank 0.2.10, pg0-embedded 0.17.0 and python-dotenv >=1.2.0.
2. Start an OpenAI-compatible LLM server separately, for example Unsloth at `http://127.0.0.1:8888/v1`.
3. Set **LLM base URL** and **LLM model ID** in Hindsight's Autark settings. The default model ID, `gpt-oss-20b`, must match the model actually served.
4. Create `<Autark root>/apps/hindsight/llm-api-key.txt` containing only the LLM API key, encoded as UTF-8. Alternatively, type the full path to an existing key file into **LLM API key file**. Do not paste the key into Autark settings. If your local endpoint ignores authentication, use a nonempty placeholder such as `local`.
5. Start Hindsight. The default API address is `http://127.0.0.1:8890`; **Open** shows the API documentation at `/docs`.

The first start downloads embedding and reranker models and initializes PostgreSQL. Allow extra time and disk space. An LLM connection is required for memory operations; a running API alone does not establish that the LLM works.

The API binds only to `127.0.0.1`. This recipe does not enable API authentication. Do not expose it through a public proxy or port forward. The LLM key authenticates Hindsight to the LLM, not clients to Hindsight. Memory content is sent to the configured LLM endpoint.

## Configuration

Use Hindsight's app settings in Autark, then restart Hindsight to apply changes. Autark passes the selected values as child-process environment variables at launch; no `.env` file is needed or loaded. `PYTHON_DOTENV_DISABLED=1` prevents a discovered `.env` from replacing the selected endpoint, key or other settings.

Use **Test** beside LLM base URL to check endpoint reachability and **Check** beside model ID to confirm the model is listed.

The settings are grouped into tabs: General, Database, LLM, Retain, Consolidation, Reflect, Embeddings, Knowledge Banks, File Processing, Workers, Maintenance and Advanced. The tabs hold the settings that are normally edited; the provider-specific and rarely used Hindsight variables live in the **Advanced** tab as plain `HINDSIGHT_API_NAME=value` lines. Defaults remain OpenAI-compatible LLM, one concurrent request, ONNX `intfloat/multilingual-e5-small` with 384 dimensions, FlashRank and `pg0://hindsight`.

A blank optional field is removed from the environment at launch, so Hindsight applies its own default. This matters for numeric limits that distinguish unset from `0`: an optional number is therefore edited as text and only accepts digits when set. Blank prefixes are also unset, not empty strings.

## Advanced environment

The **Advanced** tab has one text box for the settings that are not in the form. Write one `HINDSIGHT_API_NAME=value` per line:

```
HINDSIGHT_API_EMBEDDINGS_ONNX_BATCH_SIZE=16
HINDSIGHT_API_EMBEDDINGS_ONNX_QUERY_PREFIX="query: "
```

`#` starts a comment line; blank lines are ignored. Matching single or double quotes around a value are removed, so spaces and an empty value can be written exactly. Every line must start with `HINDSIGHT_API_`; other names are rejected at start with the offending line number, because the recipe owns the database, cache and pg0 paths. Lines are applied after the form fields, so they win over a value set in a tab. An empty value is removed like a blank field.

The **Configuration reference** link under the box opens the Hindsight variable list. Anything listed there that the recipe does not show in a tab can be added this way. Do not put credentials in the box: the value is stored in `settings.json` in plain text, so keep keys in the key-file settings.

**Suggestions** next to the box lists the variables the recipe considers safe to add, with a search field, an example value and a documentation link for each. Choose **Insert** and the line is appended below the current content; variables already written in the box are marked **Already set** and cannot be picked twice. Tuning, provider and per-operation LLM variables live there; anything not listed still works when typed by hand.

The installed dependencies support the default providers. Selecting another provider may require additional packages and configuration. Settings are not secret storage: keep keys in their separate files, and do not put credentials in the database URL. Selecting another database URL does not migrate existing data.

Existing installations must run **Update** once to ensure python-dotenv supports the disable flag. The file picker for **LLM API key file** needs an Autark build that accepts the `file` setting kind; older builds reject the manifest. The loopback bind address and app-local pg0/Hugging Face/uv infrastructure paths remain fixed by the recipe.

## Files and updates

By default, all recipe-managed runtime files stay under `<Autark root>/apps/hindsight`:

- `venv`: Python packages.
- `pg0`: database files, instance metadata and extracted PostgreSQL binaries.
- `cache`: Hugging Face, FlashRank and uv caches.
- `maintenance`: the embedding identity record used by the start guard.
- `llm-api-key.txt`: default secret file; protect it with appropriate filesystem permissions.

An explicitly selected external key file is read only. A custom database URL or FlashRank cache folder changes where those files are stored. The recipe does not edit OpenCode configuration, global environment variables or existing Hindsight installations. It does not import data from `~/.pg0` or `~/.hindsight`.

Stop Hindsight before backing up `pg0`. Keep a separate copy of the key file. Removing the app folder deletes its database and local secrets. Back up before updating; package pins do not freeze every transitive dependency. Autark also copies `settings.json` to `settings.json.bak-<timestamp>` before an update replaces it.

Embeddings use `intfloat/multilingual-e5-small` with 384 dimensions. Changing the embedding model for existing data requires re-embedding; matching dimensions alone is not sufficient. See the next section.

## Embeddings

The **Embeddings** tab edits the Memory Bank embedder. The vector space is determined by the provider, model identity, dimensions, normalization and the query/passage prefixes; a change to any of those needs a re-embed for existing memories. Batch size, concurrency, device and credentials normally do not.

Provider applicability in this recipe:

- `onnx` is installed and is the default. `ONNX model ID`, `ONNX dimensions` and `ONNX device` are in the tab; the model file, token limit, batch size, pooling, normalization and both prefixes are Advanced lines (`HINDSIGHT_API_EMBEDDINGS_ONNX_*`). `cuda` needs a CUDA build of onnxruntime, which this recipe does not install.
- `tei` works against an external Text Embeddings Inference server; set `HINDSIGHT_API_EMBEDDINGS_TEI_URL` and `HINDSIGHT_API_EMBEDDINGS_TEI_BATCH_SIZE` in Advanced.
- `openai` and other OpenAI-compatible endpoints use `HINDSIGHT_API_EMBEDDINGS_OPENAI_BASE_URL`, `_MODEL`, optional `_DIMENSIONS` and the key file setting.
- `local` needs the torch and sentence-transformers packages, which this recipe does not install. `Local model` is editable so the recipe stays compatible with an environment that has them.
- `cohere`, `google`, `nvidia`, `litellm` and the other providers Hindsight 1.3.0 knows need packages or environment variables this recipe does not provide. Add their `HINDSIGHT_API_EMBEDDINGS_*` lines only if you installed those dependencies yourself.

`HINDSIGHT_API_EMBEDDINGS_MAX_INPUT_TOKENS` and `_OPENAI_DIMENSIONS` are optional: leaving them out keeps the Hindsight default for that provider. The recipe keeps one remote embedding request and one local worker running at a time unless an Advanced line raises them.

This recipe checks the embedding settings at every start. It stores the embedding identity of the database in `<app>/maintenance/embeddings.json` and refuses to start when the settings no longer match it, because Hindsight would otherwise mix vectors from two models. The Maintenance actions below move that record forward; do not delete the file by hand.

## OpenCode

Keep the existing Hindsight plugin and configure its documented self-hosted API URL as `http://127.0.0.1:8890` (or the chosen port). The plugin needs the Hindsight API address, not the LLM address or the LLM key. Preserve the rest of your configuration.

For a client inside WSL, verify that it can reach the Windows loopback API. Connectivity depends on WSL networking; this recipe does not change it or widen the API bind address.

The optional Hindsight Control Plane is not installed. Its usual port, `9999`, is separate from the API port.

## Upstream references

- [Installation](https://hindsight.vectorize.io/developer/installation)
- [Configuration](https://hindsight.vectorize.io/developer/configuration)
- [Hindsight v1.3.0](https://github.com/vectorize-io/hindsight/tree/v1.3.0)
- [pg0 runtime paths](https://github.com/vectorize-io/pg0)
## Shared pg0 binaries

The embedded PostgreSQL binaries stay in this app by default (`<app>/pg0/installation`). Sharing Autark's copy (`<root>/runtime/pg0/installation`) is opt-in through the migration buttons, because pg0 extracts the payload without a cross-process lock: two apps starting at the same time against an empty shared folder could publish a partial installation. The migration copies the folder while the app is stopped. Each app always keeps its own databases under `<app>/pg0`.

Existing installs that still hold their own copy can switch with the **Move to Autark** button on the app settings page. Autark stops the app, backs up the folder under `<root>/backups/pg0/`, copies it to the new place and records the setting. **Move into the app** does the same in reverse. The old copy is never deleted automatically.
## Using Autark's pg0 executable

When Autark has pg0 installed as a built-in tool (`<root>/runtime/mise-data/shims/pg0.exe`), the launch command points `PG0_EXECUTABLE` at it. The bundled copy inside this app is then unused. Without that file the app keeps using its own bundled `pg0.exe`, so nothing breaks.

Recipe `2026.11.8` declares this host-executable use with `requirements.pg0: true`. Autark blocks removal of its pg0 while Hindsight is installed, even when stopped, and shows Hindsight in the blocking-app list. This protection is independent of the PostgreSQL binaries folder: choosing an app-local payload does not mean the app uses its bundled executable. Refresh the marketplace to select the newer stable recipe; pinned previews retain their own recipe declaration.

## Knowledge banks

Hindsight 1.3.0 ships knowledge banks: persistent, searchable reference collections separate from a memory bank. They are enabled by default. Autark defaults `HINDSIGHT_API_KB_EMBEDDINGS_PROVIDER` to `text`, which reuses this app's ONNX embeddings, so documents and markdown work without extra packages or an API key.

- `local` embeddings (EmbeddingGemma, multimodal) need the torch/sentence-transformers stack, which this recipe does not install.
- `openai`, `gemini`, `voyage` and `cohere` need their own provider key. The **Knowledge Banks** tab also edits model, dimensions, modalities and device, so a supported remote provider can be configured without a `.env` file.
- `text` inherits the Memory Bank embedder. Changing the Memory Bank model therefore changes the knowledge bank vector space too; with populated banks, run a supported re-index or re-ingest in an isolated deployment before the change. This recipe neither re-indexes nor re-embeds knowledge banks.
- Knowledge bank batch size and concurrency are Advanced lines (`HINDSIGHT_API_KB_EMBEDDINGS_BATCH_SIZE`, `_MAX_IN_FLIGHT`); they default to the provider values (32 and 16). Set 4 and 1 on a small machine; `0` means uncapped for concurrency.
- Knowledge banks are used by **reflect**, not by memory recall or the coding agent's automatic session recall. Ask a reflect question, or search the bank directly.
- Create and fill banks in the **Hindsight Control Plane** app (a separate marketplace app; point its API URL at this app's port) or through the Hindsight API. Then link them under a memory bank's Bank Configuration. Re-uploading with the same `document_id` replaces the document; it is not model training and does not rewrite content.
- With the `openai` (or `gemini`, `voyage`, `cohere`) provider, set the knowledge bank embeddings base URL and key file settings; they map to `HINDSIGHT_API_KB_EMBEDDINGS_BASE_URL` and `HINDSIGHT_API_KB_EMBEDDINGS_API_KEY` at launch. `text` needs neither. Both the LLM and the knowledge bank base URL accept plain `http` only for a loopback, private-range or dotless host, because the key travels with the request; a remote endpoint must use `https`.
- The recipe installs no `hindsight` CLI entry point, so the upstream `hindsight bank set-config` command is not available here; use the dashboard or the API instead.
- `Knowledge bank reranker URL` is optional and empty by default. When set, it is validated like the other endpoints at launch.

Recipe `2026.11.29` adds the missing knowledge bank fields.

Recipe `2026.11.9` adds the knowledge bank settings.

## Reflect and mental model tuning

Local reasoning models routinely exceed the upstream 300 second reflect limit. The recipe exposes these settings (defaults are a starting point, not a requirement):

| Setting | Default | Effect |
| --- | --- | --- |
| Reflect wall-clock limit | 1800 s | Total time for one reflect or mental model refresh; `0` disables the limit |
| Reflect LLM timeout | 300 s | One LLM call inside reflect |
| Reflect context budget | 24000 tokens | Accumulated context across iterations; keep it below the served model's window |
| Reflect maximum iterations | 10 | Agent iterations per reflect |
| Mental model refresh LLM timeout | 600 s | One refresh LLM call |
| Mental model refresh reasoning effort | low | Only sent when the provider supports it |
| Mental model refresh concurrency | 1 | Parallel refresh calls; keep 1 for one local server |
| Mental model refresh retries | 2 | Retries per refresh call |

If a refresh stops with `OutputTooLongError`, set **Reflect completion token limit** to a value the model server can produce; blank leaves the limit to the server. Recipe `2026.11.10` adds the reflect and mental model settings.

## Files and documents

Hindsight 1.3.0 can parse uploaded documents (PDF, Word, PowerPoint, Excel and text through markitdown, which is part of the installed package) and store the originals next to the extracted facts.

| Setting | Default | Effect |
| --- | --- | --- |
| File upload API | on | Lets clients upload documents |
| Document export API | on | Lets clients export stored documents |
| Document import API | on | Lets clients import documents into memory |
| Delete uploaded files after retain | off | Upstream defaults to on; this recipe keeps the originals, so disk use grows with every upload |
| Document parser | markitdown | Parser used for conversion |
| Allowed parsers | Advanced: `HINDSIGHT_API_FILE_PARSER_ALLOWLIST` | Blank allows every registered parser |
| Files per batch | 10 | Files in one conversion batch |
| Batch size limit (MB) | 100 | Combined size of one conversion batch |

Deleting after retain is permanent: Hindsight cannot recover a removed original. Back up before enabling it, and back up external storage if you change the storage location. A clean database or a restored logical backup does not recreate documents whose parser output or storage objects were lost outside it.

Recipe `2026.11.29` adds these settings; the parser allowlist stays in the Advanced environment textbox.

## Queue, retry and worker tuning

`HINDSIGHT_API_LLM_MAX_CONCURRENT` stays `1`, so a second request waits in Hindsight's persistent operation queue instead of overloading the local model server. The limit slows processing; it does not drop queued memories. Keep the defaults for one local model and raise them only after that server handles the load.

| Setting | Default | Effect |
| --- | --- | --- |
| LLM timeout | 600 s | One LLM request |
| Fact extraction timeout | 600 s | One retain LLM request |
| Consolidation timeout | 900 s | One consolidation LLM request |
| LLM retries | 3 | Retries after a failed request |
| LLM retry initial / maximum backoff | 5 s / 60 s | Wait before each retry |
| Fact extraction sub-batch concurrency | 1 | Parallel retain sub-batches |
| Consolidation batch size | 2 | Facts per consolidation request |
| Retain wall-clock limit | 7200 s | Whole retain task, `0` disables |
| Consolidation wall-clock limit | 14400 s | Whole consolidation task, `0` disables |
| Consolidation reconcile interval | 300 s | How often unconsolidated memories are scheduled again |
| Background worker | on | Processes queued operations serially |
| Worker slots | 2 | Operations processed at the same time; keep it small for one local model |
| Worker ID | `autark` | Identifies this installation's worker in the queue; keep it stable |
| Worker retries / retry backoff | Advanced: 10 / 60 s | Whole-operation retries |
| Operation history retention | 0 days | `0` keeps payloads so a failed task can be retried |

Recipe `2026.11.28` adds these settings and raises the existing LLM and retain timeouts. Recipe `2026.11.29` adds worker slots and the worker ID. Recipe `2026.11.31` restores these values as fixed environment defaults after `2026.11.30` moved them out of the form; an entry in the Advanced box still overrides them. Recipe `2026.11.32` folds the settings into tabs. Recipe `2026.11.33` removes the Memory tab (its fields move to Advanced), keeps only the backup folder in Maintenance, and writes a timestamped backup zip there; an empty folder setting prompts for one. Restart Hindsight after changing them.

## Maintenance actions

The app has a **Maintenance** tab with a backup-folder setting and an action button list. The actions call the `hindsight-admin.exe` that ships inside the app's virtual environment with the same environment and app-local pg0 setup as the API. Arguments are logged by Autark, so no key is passed on a command line; keys stay in their key files.

| Action | What it does |
| --- | --- |
| Check admin tool | Prints the installed admin command list. Use it to confirm the tool exists after an update. |
| Worker status | Shows the processing tasks grouped by worker for one schema. |
| Back up database | Writes `hindsight-backup-YYYYMMDD-HHMMSS.zip` to **Backup folder**. |
| Export memory bank | Prompts for bank ID and export path; defaults to `<Autark root>/backups/hindsight/bank-export.zip`. |
| Check bank integrity (dry run) | Reports broken banks without changing anything. |
| Repair memory banks | Repairs all banks; it changes data, so it asks first. |
| Re-embed memory banks | Rebuilds vectors for every schema with the current embedding settings. |
| Finish re-embedding | Releases the old vectors after a verified restart. |
| Restore database | Replaces the data in the chosen schema from a prompted archive path. This deletes the current data. |
| Import memory bank | Imports an archive into a bank that must not exist yet. |
| Decommission worker | Releases the tasks of one broken worker ID. |
| Run database migration | Runs the packaged schema migration. Use it only when an update asks for it. |

The **Maintenance** tab keeps only the **Backup folder**. **Advanced** contains one large environment textbox with suggestions for server options such as retain and reflect timeouts and extraction settings.

- **Backup folder**: keep it under `<Autark root>/backups/hindsight/` so an app removal does not delete it. Each run writes a new timestamped zip; an empty value prompts for a folder.

Maintenance actions ask for the schema, and for any bank ID, export, restore, import or worker value they need, in the interactive terminal. The schema defaults to `public`; bank export defaults to `<Autark root>/backups/hindsight/bank-export.zip`.

Back up before restore, repair or a migration. A restore replaces the schema wholesale; a config revert is not a rollback. This recipe does not offer cancel or rollback for these commands, and a killed process is reported as a failure, not as success.

## Changing the embedding model

The start guard makes the migration order explicit:

1. With Hindsight **running on the old settings**, change the embedding settings you want. Startup refuses the new settings while the stored vectors still belong to the old model, so keep the app running until step 3.
2. Run **Re-embed memory banks**. It reads the new settings from the environment, keeps the running API on the old model and asks the database to swap each schema. Recall may be degraded and old-model writes are rejected while this runs.
3. Stop and start Hindsight. The guard now recognises the swapped state and lets the app start, with a reminder.
4. Run **Finish re-embedding**. It releases the old vectors and records the new embedding identity.

If the fill fails, run it again with the same settings; it resumes. Do not change the settings again mid-way, and do not treat a killed run as success. If Hindsight cannot start because the action needs a running database, start it once with the **old** settings, stop it, then run the action and continue from step 2.

Knowledge banks are not re-embedded by this action. With the `text` provider they inherit the Memory Bank embedder, so change the model only after a supported re-index or re-ingest path is available for populated banks; otherwise keep the old model. Re-ingesting is not lossless: preserve originals and document IDs, and test a small known-answer document through the Control Plane or the API before a cutover.

Recipe `2026.11.34` includes the maintenance actions and the start guard.
