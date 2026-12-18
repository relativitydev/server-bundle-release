# Rotate an Elasticsearch API Key using the Relativity Server CLI

The `rotate-api-key` command creates a new Elasticsearch API key, persists it to the Relativity Secret Store, and invalidates the old key. Each run rotates one key. Run this command periodically to rotate expiring keys or as part of a scheduled security practice.

> [!NOTE]
> It is recommended to run the CLI from the Primary SQL Server.

> This guide assumes the Relativity Server bundle was extracted to `C:\Server.Bundle.x.y.z` or a similar directory chosen by the user.

## Which keys are rotated

Setup creates up to three API keys on two Elasticsearch clusters (`rel-datagrid` only when Data Grid Audit is set up). Choose the key to rotate with the `--cluster` option or from the menu.

| Choice | Key rotated | Elasticsearch cluster | Used by |
|--------|-------------|-----------------------|---------|
| `rel-cluster-infrawatch` | `rel-infrawatch` | InfraWatch | The Environment Watch monitoring agents |
| `rel-cluster-datagrid` | `rel-datagrid` | DataGrid | Data Grid Audit |
| `rel-cluster-alerts` | `rel-alerts` | InfraWatch | Relativity Alerts (the Alert Manager agent) |

> [!NOTE]
> The `rel-cluster-alerts` choice requires Relativity Server CLI version 102.1.62 or later. With earlier versions, the `rel-alerts` key can only be renewed by running the full Environment Watch setup again.

For each run, the CLI creates the new key, validates it, invalidates the old key, and then saves the new key to the Secret Store.

## Prerequisites

- The Server-bundle zip file, which contains the Relativity Server CLI (`relsvr.exe`), has been downloaded ([download link](https://github.com/relativitydev/server-bundle-release/releases)) and extracted to `C:\Server.Bundle.x.y.z`
- Relativity Server CLI version 102.1.17 or later. The `rotate-api-key` command was added in 102.1.17. Keep the CLI on the same version as Environment Watch: if Environment Watch is older, upgrade Environment Watch and use the matching CLI. The `rel-cluster-alerts` choice requires version 102.1.62 or later.
- Access to the Relativity Secret Store (Whitelisted for Secret Store access. Please see [here](https://help.relativity.com/Server2025/Content/System_Guides/Secret_Store/Secret_Store.htm#Configuringclients) for information on whitelisting.)
- Elasticsearch is running and accessible
- The initial Environment Watch setup has been completed. See [Set up Environment Watch using the Relativity Server CLI](./elastic-stack-setup-02-environment-watch.md)

## Options

| Flag | Short alias | Description | Default |
|------|-------------|-------------|---------|
| `--cluster <value>` | `-c` | The key to rotate. Valid values: `rel-cluster-infrawatch` (rotates the `rel-infrawatch` key), `rel-cluster-datagrid` (rotates the `rel-datagrid` key), `rel-cluster-alerts` (rotates the `rel-alerts` key on the InfraWatch cluster). The value is not case-sensitive | Prompted interactively |
| `--quiet` | | Suppress confirmation and expiry prompts; auto-confirms with the default 180-day expiry. Requires `--cluster`. The validity period cannot be changed in quiet mode; to use a different number of days, run the command interactively | `false` |
| `--dryrun` | | Preview what would happen without making any changes to Elasticsearch or the Secret Store | `false` |

## When to rotate

Rotate the keys before they expire. The keys that setup creates are valid for 180 days by default. Environment Watch reports the remaining days for each key and raises the **Elasticsearch API Key – Expiring Within 30 Days** alert when a key has fewer than 30 days left. To see which key is expiring, open **Stack Management** > **Security** > **API keys** in Kibana and check the expiry of the `rel-infrawatch`, `rel-datagrid` and `rel-alerts` keys. Then run `rotate-api-key` with the choice for that key.

Also rotate a key immediately if you suspect it was exposed. If the `rel-alerts` key expires or is invalidated, Relativity Alerts loses access to Elasticsearch.

## Usage

### Interactive

Running `rotate-api-key` without any flags launches an interactive session. The CLI prompts you to select the key to rotate.

```
C:\Server.Bundle.x.y.z\relsvr.exe rotate-api-key

Relativity Server CLI - 102.1.62
Copyright (c) 2026, Relativity ODA LLC

Select the Elasticsearch cluster to rotate the API key for:

> rel-cluster-infrawatch
  rel-cluster-datagrid
  rel-cluster-alerts
```

After you select a choice, the CLI displays the ID, name, and number of days remaining before expiry of the current key, then asks you to confirm the rotation. Entering `n` aborts with no changes made:

```
Key rotation aborted. No changes were made.
```

Entering `y` continues to prompt for a validity period in days (a whole number of 1 or more), then performs the rotation.

**InfraWatch** (rotates `rel-infrawatch`):

```
Current API key ID: g9tMUp8BVmBEyCHxvRon  (name: rel-infrawatch)
Days remaining before expiry: 179
Rotate API key for cluster 'rel-cluster-infrawatch'? This will invalidate the current key. [y/n] (n): y
How many days should the new key be valid? (180): 180

API key rotation completed ----------------------------------------- 100%

Successfully rotated the Elasticsearch API key and persisted the new key to the Secret Store.
```

**DataGrid** (rotates `rel-datagrid`):

```
Current API key ID: idtNUp8BVmBEyCHxYC02  (name: rel-datagrid)
Days remaining before expiry: 179
Rotate API key for cluster 'rel-cluster-datagrid'? This will invalidate the current key. [y/n] (n): y
How many days should the new key be valid? (180): 180

API key rotation completed ----------------------------------------- 100%

Successfully rotated the Elasticsearch API key and persisted the new key to the Secret Store. Please restart all Relativity services, including "kCura Edds Agent Manager," "kCura Edds Web Processing Manager," and "kCura Service Host Manager" on each server contained within this Relativity instance to complete the API key rotation.
```

**Relativity Alerts** (rotates `rel-alerts` on the InfraWatch cluster):

```
Current API key ID: nToyg6IB79RGiIRQUlEo  (name: rel-alerts)
Days remaining before expiry: 179
Rotate the 'rel-alerts' API key on cluster 'rel-cluster-infrawatch'? This will invalidate the current 'rel-alerts' key. [y/n] (n): y
How many days should the new key be valid? (180): 180

API key rotation completed ----------------------------------------- 100%

Successfully rotated the 'rel-alerts' Elasticsearch API key and persisted the new key to the Secret Store. Restart the "kCura Edds Agent Manager" service on the server that runs the Alert Manager agent so Relativity Alerts uses the new key. Without a restart, the agent reads the new key within 60 minutes, and Relativity Alerts cannot query Elasticsearch until then.
```

Follow the steps in [After the rotation](#after-the-rotation) to finish.

### Rotate with a pre-selected cluster

Use `--cluster` to choose the key directly, skipping the selection menu. The CLI still displays the current key information and asks for confirmation before rotating.

```
C:\Server.Bundle.x.y.z\relsvr.exe rotate-api-key --cluster rel-cluster-alerts

Relativity Server CLI - 102.1.62
Copyright (c) 2026, Relativity ODA LLC

Current API key ID: nToyg6IB79RGiIRQUlEo  (name: rel-alerts)
Days remaining before expiry: 179
Rotate the 'rel-alerts' API key on cluster 'rel-cluster-infrawatch'? This will invalidate the current 'rel-alerts' key. [y/n] (n): y
How many days should the new key be valid? (180): 180

API key rotation completed ----------------------------------------- 100%

Successfully rotated the 'rel-alerts' Elasticsearch API key and persisted the new key to the Secret Store. Restart the "kCura Edds Agent Manager" service on the server that runs the Alert Manager agent so Relativity Alerts uses the new key. Without a restart, the agent reads the new key within 60 minutes, and Relativity Alerts cannot query Elasticsearch until then.
```

The prompts and messages for `rel-cluster-infrawatch` and `rel-cluster-datagrid` are the same as in [Interactive](#interactive).

Use the `-c` short alias to achieve the same result:

```
C:\Server.Bundle.x.y.z\relsvr.exe rotate-api-key -c rel-cluster-alerts
```

### Quiet mode (automated / scripted rotation)

Combining `--quiet` with `--cluster` suppresses all prompts, auto-confirms the rotation, and uses the default 180-day expiry. This is suitable for scheduled or unattended scripts. Quiet mode requires `--cluster`: without it, the CLI cannot show the selection menu, so the command fails with `This operation requires input and is not supported in quiet/automation mode.` and exits with exit code 2.

```
C:\Server.Bundle.x.y.z\relsvr.exe rotate-api-key --quiet --cluster rel-cluster-alerts

Relativity Server CLI - 102.1.62
Copyright (c) 2026, Relativity ODA LLC

Current API key ID: gzo0g6IB79RGiIRQKIIk  (name: rel-alerts)
Days remaining before expiry: 9

API key rotation completed ----------------------------------------- 100%

Successfully rotated the 'rel-alerts' Elasticsearch API key and persisted the new key to the Secret Store. Restart the "kCura Edds Agent Manager" service on the server that runs the Alert Manager agent so Relativity Alerts uses the new key. Without a restart, the agent reads the new key within 60 minutes, and Relativity Alerts cannot query Elasticsearch until then.
```

```
C:\Server.Bundle.x.y.z\relsvr.exe rotate-api-key --quiet --cluster rel-cluster-infrawatch

Relativity Server CLI - 102.1.62
Copyright (c) 2026, Relativity ODA LLC

Current API key ID: 5UkeV58BbZgP437jfiJ8  (name: rel-infrawatch)
Days remaining before expiry: 179

API key rotation completed ----------------------------------------- 100%

Successfully rotated the Elasticsearch API key and persisted the new key to the Secret Store.
```

```
C:\Server.Bundle.x.y.z\relsvr.exe rotate-api-key --quiet --cluster rel-cluster-datagrid

Relativity Server CLI - 102.1.62
Copyright (c) 2026, Relativity ODA LLC

Current API key ID: gUkdV58BbZgP437jHQNQ  (name: rel-datagrid)
Days remaining before expiry: 179

API key rotation completed ----------------------------------------- 100%

Successfully rotated the Elasticsearch API key and persisted the new key to the Secret Store. Please restart all Relativity services, including "kCura Edds Agent Manager," "kCura Edds Web Processing Manager," and "kCura Service Host Manager" on each server contained within this Relativity instance to complete the API key rotation.
```

The command exits with exit code 2 if the rotation fails, so a scheduled task can detect a failed run. See [If the rotation fails](#if-the-rotation-fails).

### Dry run

Use `--dryrun` to simulate the rotation without making any changes. The CLI displays the current key information, accepts the same prompts as a normal rotation, then confirms the simulation without writing to Elasticsearch or the Secret Store. A dry run only reads the current state of the key; it does not create a test key or test the write to the Secret Store, so a successful dry run does not guarantee that the real rotation will succeed.

```
C:\Server.Bundle.x.y.z\relsvr.exe rotate-api-key --cluster rel-cluster-alerts --dryrun

Relativity Server CLI - 102.1.62
Copyright (c) 2026, Relativity ODA LLC

Current API key ID: nToyg6IB79RGiIRQUlEo  (name: rel-alerts)
Days remaining before expiry: 179
Rotate the 'rel-alerts' API key on cluster 'rel-cluster-infrawatch'? This will invalidate the current 'rel-alerts' key. [y/n] (n): y
How many days should the new key be valid? (180): 180
DryRun mode: No changes were committed. The 'rel-alerts' API key would be rotated.
```

For `rel-cluster-infrawatch` and `rel-cluster-datagrid`, the last line is:

```
DryRun mode: No changes were committed. The API key rotation was simulated successfully.
```

### When no `rel-alerts` key is stored

Some environments have no `rel-alerts` secret in the Secret Store, for example an environment that was upgraded without running the full setup again after the `rel-alerts` key was introduced. `rotate-api-key` cannot rotate a key that is not stored, so `--cluster rel-cluster-alerts` fails in that case. The CLI shows a warning, then an error, and exits with exit code 2. No key is created or invalidated, and the Secret Store is not changed:

```
Could not retrieve current state: <reason>. Proceed with caution.
...
Error: <details>
```

A dry run shows the same warning but still reports that the key would be rotated, because it does not call Elasticsearch to rotate the key.

To create the `rel-alerts` key, run `relsvr setup` again and choose **Rerun Setup**. See [Set up Environment Watch using the Relativity Server CLI](./elastic-stack-setup-02-environment-watch.md).

> [!NOTE]
> Rerunning a setup creates new API keys. **Rerun Setup** for Environment Watch creates a new `rel-infrawatch` key as well as the `rel-alerts` key. **Rerun Setup** for Data Grid creates a new `rel-datagrid` key. The new keys are saved to the Secret Store. The previous keys are not invalidated and stay active until they expire.

### Invalid cluster value

If an unrecognized value is passed to `--cluster`, the CLI rejects it immediately and lists the valid options.

```
C:\Server.Bundle.x.y.z\relsvr.exe rotate-api-key --cluster infrawatch

Relativity Server CLI - 102.1.62
Copyright (c) 2026, Relativity ODA LLC

Invalid --cluster value 'infrawatch'. Valid values are: rel-cluster-infrawatch, rel-cluster-datagrid, rel-cluster-alerts
```

## After the rotation

The old key is invalidated as soon as the rotation completes, but services keep using the key they already loaded until they read the new one. Restart the services below to finish the rotation.

**After rotating `rel-cluster-infrawatch`** (`rel-infrawatch`):

1. Restart the **Relativity Environment Watch** Windows service on each monitored server so that the monitoring agent uses the new `rel-infrawatch` key. Without a restart, the agent reads the new key within 60 minutes, and monitoring data does not reach Elasticsearch until then.

    ```powershell
    Restart-Service -Name "Relativity Environment Watch"
    ```

2. Wait 2–5 minutes, then confirm in Kibana that the **Monitoring Agents** dashboard shows hosts reporting. If data does not resume, see [Environment Watch Not Working After API Key Rotation](../troubleshooting/monitoring-agent-and-otel-collector.md#environment-watch-not-working-after-api-key-rotation).

**After rotating `rel-cluster-alerts`** (`rel-alerts`):

1. Restart the **kCura EDDS Agent Manager** service on the server that runs the **Alert Manager** agent, so that Relativity Alerts uses the new `rel-alerts` key. Without a restart, the agent reads the new key within 60 minutes, and Relativity Alerts cannot query Elasticsearch until then.

    ```powershell
    Restart-Service -DisplayName "kCura EDDS Agent Manager"
    ```

2. Confirm that Relativity Alerts works, as described in [Relativity Alerts](#relativity-alerts).

**After rotating `rel-cluster-datagrid`** (`rel-datagrid`):

- Restart all Relativity services, including `kCura Edds Agent Manager`, `kCura Edds Web Processing Manager`, and `kCura Service Host Manager`, on each server in the Relativity instance. If the Audit tab does not load afterwards, see [Data Grid Audit Troubleshooting](../troubleshooting/datagrid-audit-troubleshooting.md).

## Verify the rotation

### Kibana API keys

1. In Kibana, navigate to **Stack Management** > **Security** > **API keys**.
2. Confirm a new key with the name of the rotated key (`rel-infrawatch`, `rel-datagrid` or `rel-alerts`) appears at the top of the list with a recent creation timestamp and an expiry approximately 180 days in the future (or the number of days you entered).

![Kibana API keys page showing newly rotated rel-infrawatch and rel-datagrid keys](../../resources/RotateApiKey-Kibana-After.png)

### Secret Store

To confirm the new API key was persisted, use the Secret Store CLI to read the secret for the rotated key. To compare values, read the secret both before and after running `rotate-api-key` — the `api-key` value should differ between the two reads.

From an elevated PowerShell on the Secret Store server, navigate to `C:\Program Files\Relativity Secret Store\Client\` and run the read command for the rotated key:

**InfraWatch (`rel-infrawatch`):**

```
.\secretstore.exe secret read /database/elasticsearch/clusters/rel-cluster-infrawatch/security/api-keys/rel-infrawatch
```

**Relativity Alerts (`rel-alerts`, on the InfraWatch cluster):**

```
.\secretstore.exe secret read /database/elasticsearch/clusters/rel-cluster-infrawatch/security/api-keys/rel-alerts
```

**DataGrid (`rel-datagrid`):**

```
.\secretstore.exe secret read /database/elasticsearch/clusters/rel-cluster-datagrid/security/api-keys/rel-datagrid
```

Each secret contains an `api-key` value (the new encoded key) and a `min-version` value (the Elasticsearch version recorded for the cluster). The rotation does not change `min-version`.

### Elasticsearch Dev Tools (optional)

To confirm that the old key has been invalidated and the new key is active, query the Elasticsearch security API in Kibana Dev Tools.

1. In Kibana, navigate to **Dev Tools** > **Console**.
2. To list the active keys by name, run the query for the rotated key. After a successful rotation, the query returns only the new key:

    ```
    GET /_security/api_key?name=rel-infrawatch&active_only=true
    GET /_security/api_key?name=rel-alerts&active_only=true
    GET /_security/api_key?name=rel-datagrid&active_only=true
    ```

3. To inspect a specific key, run the following query, replacing `<key_id>` with the ID of the key to inspect. The CLI prints the ID of the key it is about to replace as `Current API key ID`:

    ```
    GET /_security/api_key?id=<key_id>
    ```

4. Verify the results:
    - The old key shows `"invalidated": true`.
    - The new key shows `"invalidated": false`.

**Old key — invalidated:**

![Old API key showing invalidated: true in Elasticsearch Dev Tools](../../resources/RotateApiKey-InfraWatch-DevTools-OldKey.png)

**New key — active:**

![New API key showing invalidated: false in Elasticsearch Dev Tools](../../resources/RotateApiKey-InfraWatch-DevTools-NewKey.png)

### Relativity Alerts

After you rotate the `rel-alerts` key and restart the **kCura EDDS Agent Manager** service, confirm that Relativity Alerts works with the new key:

1. In Relativity, open the **Alerts** tab and the **Logs & Dashboards** tab. The alerts and dashboards from Kibana should load without errors.
2. Optionally, repeat the alert test in [Install Relativity Alerts](./ew-02-relativity-alerts.md#verification) to confirm that a new alert appears in the bell icon flyout.

## If the rotation fails

The CLI writes the error to the console, starting with `Error:`, and exits with exit code 2.

**The new key could not be created or validated, or the old key could not be invalidated:**

- The Secret Store is not changed, and the old key keeps working if it was not invalidated, so services keep running.
- If the new key was already created, it stays in Elasticsearch but nothing uses it. After you rerun the command, you can invalidate it in **Stack Management** > **Security** > **API keys**, so that only the key in the Secret Store remains active.
- Fix the cause named in the error (for example, Elasticsearch is not reachable), then run the command again.

**The new key could not be saved to the Secret Store:**

```
ERROR: Secret Store write failed. The agent cannot connect until the new key is persisted. New key ID: <key_id>. Run 'relsvr setup' to recover.
```

At this point the old key is already invalidated, so the component that uses the key cannot connect until a valid key is saved. Run `relsvr setup` to enter the credentials again and restore connectivity, then confirm that the secret holds a new key as described in [Secret Store](#secret-store).

**The current state of the key could not be read:**

```
Could not retrieve current state: <reason>. Proceed with caution.
```

This is a warning. The CLI could not read the key's ID, name, or remaining days, for example because the stored key is no longer in Elasticsearch. You can still continue with the rotation. If no key is stored at all, the rotation fails; see [When no `rel-alerts` key is stored](#when-no-rel-alerts-key-is-stored).

If the Audit tab does not load after rotating the DataGrid API key, refer to [Data Grid Audit Troubleshooting](../troubleshooting/datagrid-audit-troubleshooting.md).
