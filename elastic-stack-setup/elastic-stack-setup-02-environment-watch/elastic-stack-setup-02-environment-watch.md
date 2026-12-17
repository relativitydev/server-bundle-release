# Set up Environment Watch using the Relativity Server CLI

> [!NOTE]
> This step is required for Environment Watch.

> It is recommended to run the CLI from the Primary SQL Server.

### Prerequisites

- Elastic Stack Certificates are installed on all Servers
- Verify that the Elastic Stack services (Elasticsearch, Kibana, and APM) are    running
- Access to Elastic Stack, Primary SQL Server, and Secret Store (Whitelisted for Secret Store access. Please see [here](https://help.relativity.com/Server2024/Content/System_Guides/Secret_Store/Secret_Store.htm#Configuringclients) for information on whitelisting.)
- The Server-bundle zip file, which contains the Relativity Server CLI (`relsvr.exe`), has been downloaded ([download link](https://github.com/relativitydev/server-bundle-release/releases)) and extracted to `C:\Server.Bundle.x.y.z`

### Set up instructions

1. Open elevated command prompt/powershell. Run the below command. Select Environment Watch

	```
	C:\Server.Bundle.x.y.z\relsvr.exe setup

	Relativity Server CLI - 24.0.1196
	Copyright (c) 2025, Relativity ODA LLC

	What would you like to setup?
	  DataGrid
	> Environment watch
	  Exit
	```

2. Confirm the Environment Watch setup.

	```
	Confirm you would like to perform the 'Environment Watch' setup [y/n] (y): y
	```

2. Enter the required Relativity parameters.

	```
	Existing settings do not exist
	Enter the Relativity admin username (relativity.admin@kcura.com): relativity.admin@kcura.com
	Enter the Relativity admin password: *********
	Enter the Relativity instance url (https://emttest/Relativity): https://emttest/Relativity
	Relativity instance is verified
	```

4. Enter the required Elastic Stack parameters.

	```
	Enter the Elasticsearch admin username (elastic): elastic
	Enter the Elasticsearch admin password: *********
	Enter the Elasticsearch cluster endpoint URL (https://emttest:9200): https://emttest:9200
	Elasticsearch cluster endpoint URL is verified
	Enter the Elasticsearch APM Server endpoint URL (http://emttest:8200): http://emttest:8200
	Enter the Elasticsearch Kibana endpoint URL (http://emttest:5601): http://emttest:5601
	```

5. The CLI will now apply the necessary configurations. Please wait for the process to finish.

	```
	Elasticsearch Kibana URL is verified
	API Key creation and validation completed ------------------------- 100%
	OAuth2 client exists ---------------------------------------------- 100%
	Relativity secret store updated ----------------------------------- 100%
	Relativity logging updated ---------------------------------------- 100%
	Relativity toggles updated ---------------------------------------- 100%
	Relativity AppDomain monitoring enabled --------------------------- 100%
	APM settings updated ---------------------------------------------- 100%
	Elasticsearch indexes updated ------------------------------------- 100%
	Kibana Tag imported ----------------------------------------------- 100%
	Kibana IndexPattern imported -------------------------------------- 100%
	Kibana SavedSearch imported --------------------------------------- 100%
	Kibana Dashboard imported ----------------------------------------- 100%
	Kibana Alert imported --------------------------------------------- 100%
	Kibana Custom Role created. --------------------------------------- 100%
	Relativity installation SQL record updated ------------------------ 100%

	The Environment Watch setup has been completed. The Relativity Environment Watch installer package should now be installed within each server contained within this Relativity instance. As each server is setup for monitoring, restart all Relativity services within the machine including "kCura Edds Agent Manager," "kCura Edds Web Processing Manager," and "kCura Service Host Manager" to begin sending telemetry to Elasticsearch.

	```

6. Successful completion indicates that Environment Watch is configured. The setup process will automatically retry three times on parameter entry errors before exiting. If it exits, the process must be restarted..

Refer to the [Troubleshooting Guide](../troubleshooting/relativity-server-cli.md) if you encounter any issues.

## Managing ILM Retention

By default, Environment Watch uses the retention periods configured in Elasticsearch Index Lifecycle Management (ILM) policies. To view or update the retention period for logs, metrics, or traces data streams after setup, use the `configure-retention` command:

See [Configure Elasticsearch ILM Retention using the Relativity Server CLI](./ew-03-extensibility-configuration/ew-extensibility-configuration-03-retention-policy.md#configure-elasticsearch-ilm-retention-using-the-relativity-server-cli) for full instructions, including interactive mode, quiet mode for scripted updates, and how to verify changes in Kibana Dev Tools.

## API Key Expiry and Rotation

The setup creates Elasticsearch API keys that are valid for 180 days by default: `rel-infrawatch` (used by the Environment Watch monitoring agents) and `rel-alerts` (used by Relativity Alerts) on the InfraWatch cluster, and `rel-datagrid` on the DataGrid cluster if Data Grid Audit is set up. Rotate the keys before they expire to avoid authentication failures. The `rotate-api-key` command rotates one key per run: `--cluster rel-cluster-infrawatch` rotates `rel-infrawatch`, `--cluster rel-cluster-datagrid` rotates `rel-datagrid`, and `--cluster rel-cluster-alerts` rotates `rel-alerts`. For example:

```
C:\Server.Bundle.x.y.z\relsvr.exe rotate-api-key --cluster rel-cluster-alerts
```

See [Rotate an Elasticsearch API Key using the Relativity Server CLI](./elastic-stack-rotate-api-key-environment-watch.md) for full instructions, including quiet mode for scripted rotation, the services to restart afterwards, and how to verify the new key in Kibana and the Secret Store.

## Next Steps

* [Click here to continue Environment Watch Setup](./ew-01-install-monitoring-agents.md)



