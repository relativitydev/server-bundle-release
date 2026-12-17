# Install Relativity Alerts

> [!NOTE]
> This step is required for Environment Watch. From Relativity Server 2026 onwards, the Relativity Alerts application is installed automatically during the installation or upgrade of Relativity Server. Manual installation is required only for Relativity Server 2024 Patch 2 and Relativity Server 2025.

## Summary
The Relativity Alerts application is a new application as part of the Relativity Environment Watch suite. Its main functionality is to alert Relativity System Administrators to a variety of Environmental and Application related issues on a Relativity instance within Relativity web interface. It replaces a previous "Legacy Alerts" functionality with a new Open Telemetry based implementation with Elastic Stack backend. It allows in real time to notify Relativity System Administrators about issues, redirect them to easily readable dashboards with performance and health information, as well as accompanied by a comprehensive resolution guidelines.

## Permissions
- To install the application, access it, and receive alerts, the user must be part of the Relativity System Administrators Group.
- To access Kibana dashboards and saved searches a new account must be created for each user and be assigned to the custom Kibana role which is installed during the Environment Watch CLI setup. See [Create Kibana Users for Dashboard Access](#create-kibana-users-and-assign-roles) for more information.
	

## Installation

> [!NOTE]
> These steps apply only to Relativity Server 2024 Patch 2 and Relativity Server 2025. For Relativity Server 2026 onwards, no manual installation is required. Skip this section and proceed to [Verification](#verification).

To install the Relativity Alerts application on your Relativity instance:
1. Log in to Relativity as a System Administrator.
2. Navigate to the Application Library tab.
3. Click **Upload Application**<br/>
	![relativity_alerts_installation_001](../../resources/relativity_alerts_installation_001.png)
4. Click **Select File**.<br/>
	![relativity_alerts_installation_002](../../resources/relativity_alerts_installation_002.png)
5. The [Environment Watch bundle](https://github.com/relativitydev/server-bundle-release/releases) contains a RAPs folder with subfolders organized by Relativity Server version. Each subfolder **Server202X** contains the corresponding Relativity Alerts RAP file for that Relativity Server version.
	
	![relativity_alerts_installation_007](../../resources/relativity_alerts_installation_007.png)
	
	Navigate to the subfolder that matches your Relativity Server version, select the Relativity Alerts RAP file, and then click **Open**.<br/>
	![relativity_alerts_installation_003](../../resources/relativity_alerts_installation_003.png)
6. Click **Save** to upload the file to the Application Library.<br/>
	![relativity_alerts_installation_004](../../resources/relativity_alerts_installation_004.png)
	![relativity_alerts_installation_005](../../resources/relativity_alerts_installation_005.png)
	![relativity_alerts_installation_006](../../resources/relativity_alerts_installation_006.png)

A list of common install issues and their resolutions are available at the [troubleshooting guide](../troubleshooting/relativity_alerts_troubleshooting.md).

## Verification
1. Navigate to the **Alerts** tab, you should see all alerts available in Kibana.<br/>
    ![relativity_alerts_verification_001](../../resources/relativity_alerts_verification_001.png)
2. Navigate to **Logs & Dashboards** tab, you should see all Environment Watch dashboards and saved searches available in Kibana.<br/>
    ![relativity_alerts_verification_002](../../resources/relativity_alerts_verification_002.png)
3. When on **Logs & Dashboards** tab, find **Alerts Overview88 dashboard and click the link. A new web browser tab will be created and you should be redirected to "Alerts Overview" dashboard in Kibana. If you have not logged in into Kibana yet, you will be prompted with a Kibana login page. Please login with your Kibana user account with privileges.<br/>
    ![relativity_alerts_verification_003_001](../../resources/relativity_alerts_verification_003_001.png)
    ![relativity_alerts_verification_003_002](../../resources/relativity_alerts_verification_003_002.png)
    ![relativity_alerts_verification_003_003](../../resources/relativity_alerts_verification_003_003.png)
4. To confirm that the alerting functionality is operational, please do the following:
   
	a. Go to the Agents tab<br/>

	b. Select **File Deletion Manager** agent and disable it.<br/>
	![relativity_alerts_verification_004_001](../../resources/relativity_alerts_verification_004_001.png)

	c. Within the next 30-60 seconds, the bell icon, in the top-right corner, will indicate that there is a new Alert.<br/>
	![relativity_alerts_verification_004_002](../../resources/relativity_alerts_verification_004_002.png)

    d. Click on the bell icon, and you should be able to see the active **One or more agents are disabled** alert in the alert flyout.<br/>
	![relativity_alerts_verification_004_003](../../resources/relativity_alerts_verification_004_003.png)

	e. Click on the question mark icon next to the **One or more agents are disabled** alert, and you will be redirected to the resolution guidance for this alert in a new tab of your web browser.<br/>
    ![relativity_alerts_verification_004_004](../../resources/relativity_alerts_verification_004_004.png)<br/>
    ![relativity_alerts_verification_004_005](../../resources/relativity_alerts_verification_004_005.png)
	
	f. Return to the previous tab in Relativity, then click on the bell icon in the top-right corner. When the alert flyout opens, click on the 'One or more agents are disabled' alert, and you will be redirected to a filtered list of disabled agents in the Agents tab within Relativity.<br/>
	![relativity_alerts_verification_004_006](../../resources/relativity_alerts_verification_004_006.png)
	
	g. While on Agents tab, please remember to enable the **File Deletion Manager** agent.

If any of the previous steps have failed, or any errors were displayed, please see [troubleshooting guide](../troubleshooting/relativity_alerts_troubleshooting.md) for more information.

## API Key Expiry and Rotation

Relativity Alerts connects to Elasticsearch with the `rel-alerts` API key that the Environment Watch setup creates on the InfraWatch cluster. The key is valid for 180 days by default. If it expires or is invalidated, Relativity Alerts loses access to Elasticsearch.

Rotate the key before it expires by running the `rotate-api-key` command with the `rel-cluster-alerts` choice. This rotates only the `rel-alerts` key:

```
C:\Server.Bundle.x.y.z\relsvr.exe rotate-api-key --cluster rel-cluster-alerts
```

Then restart the **kCura EDDS Agent Manager** service on the server that runs the **Alert Manager** agent, so that Relativity Alerts uses the new key. Without a restart, the agent reads the new key within 60 minutes.

See [Rotate an Elasticsearch API Key using the Relativity Server CLI](./elastic-stack-rotate-api-key-environment-watch.md) for full instructions, including how to verify the new key.

# Create Kibana Users and Assign Roles

To access Kibana dashboards and saved searches, a new account must be created for each user and be assigned to the custom Kibana role that was installed during the Environment Watch CLI setup.

### Creating Kibana Users with Dashboard Access
To create a Kibana user and assign the custom Kibana role:
1. Log in to Kibana as a user with administrative privileges.
2. Navigate to **Stack Management** > **Security** > **Users**.
3. Click **Create user**.
4. Fill out the following:
	- **Username**: A unique login name (e.g., `alerts_dashboard_user`).<br/>
	- **Password**: Set a strong password.<br/>
	- **Full name / Email address**: Optional but recommended.<br/>
5. Under **Roles**, search for and assign the `relativity_dashboard_user` role. Optionally, also assign the `monitoring_user` to enable access to Stack Monitoring.
6. Click **Create user** to save.  
![](../../resources/custom_kibana_role.png)

> [!WARNING]
> Users must log in with this account to access the Kibana dashboards and saved searches provided by Environment Watch.


### Congratulations!

You have reached the end of the setup process. If you are still running into any issues, please refer to the  [Troubleshooting Guides](../troubleshooting/environment_watch_troubleshooting.md) for further assistance.

## Next Step

[Click here for the next step](./ew-03-extensibility-configuration/ew-03-extensibility-configuration.md)
