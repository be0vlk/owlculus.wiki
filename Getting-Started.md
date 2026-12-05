# Getting Started with Owlculus

Owlculus helps you organize investigations into Cases, collect Entities and Evidence, and run OSINT Plugins and Hunts.

This page assumes Owlculus is installed and you have an administrator account. If not, start with [[Installation]].

## Create your first Case

### 1. Create and select a Case

1. Open **Cases**.
2. Click **New Case**, or **Create First Case** when no Cases are listed.
3. Enter a descriptive **Title**.
4. Select the **Client**, using **Personal** for work without an external client.
5. Under **Assign Users**, add users if needed and mark a lead where appropriate.
6. If Strixy is available, optionally turn on **Enable Strixy** to let the Strixy AI assistant read this Case.
7. Click **Create Case**.
8. Open the Case from the list.

![Cases list](images/cases.png)

![New Case dialog](images/case-new.png)

The active Case, shown in the switcher at the top of the sidebar, determines the context for **Dashboard**, **Tasks**, **Plugins**, **Hunts**, and **Strixy**. Check the active Case before submitting work. The switcher lists Cases by case number and leaves out closed Cases, unless the closed Case is the active one. Administrators also see **Admin** and **Clients** in the sidebar; everyone sees **Settings**.

On **Clients**, right-click a client to edit or delete it. In **Admin**, right-click a row in the users, invites, task templates or API keys table for the same actions as its buttons, such as resetting a password or copying an invite link. A user's **⋮** button shows the same list as its right-click menu.

If no Case is accessible, create one if your role allows it or ask an administrator for access. Case-specific navigation may remain unavailable until an accessible Case is selected.

### 2. Explore the Case workspace

The compact header identifies the Case. Click **Case details** to open its details side panel.

The workspace tabs are:

1. **Entities**
2. **Evidence**
3. **Notes**
4. **Plugins & Hunts**
5. **Tasks**

![Case workspace showing the Entities tab](images/case-workspace.png)

Tasks on the **Tasks** page and the Case's **Tasks** tab are listed in groups by status. If your role allows it, type a title in **Add a task, press Enter** to add one, optionally picking an assignee, priority and due date first. Change a task's status, priority, due date or assignee in place from its row, or drag the row onto another status group to change its status.

Right-click a task, on the **Tasks** page or the Case's **Tasks** tab, to open it or change its status, priority, assignee or due date, or to delete it. On the **Tasks** page, with several tasks selected, right-click one of them to bulk assign or change status. The menu only shows what your role allows. Every action in it is also available from the task row or the bulk bar.

The **Plugins & Hunts** tab contains combined execution history. Analysts see it as **Plugins**. Analysts can view this history for accessible Cases, but the **Hunts** page is not shown to Analysts.

### 3. Add an Entity

1. Open **Entities**.
2. Click **Add Entity**.
3. Choose **Person**, **Company**, **Domain**, **IP Address**, or **Vehicle**.
4. Complete the required identity fields and any useful additional information.
5. Review any possible-duplicate notice.
6. Click **Add Entity** to save.

![Add New Entity dialog](images/entity-add.png)

Right-click an Entity row to open or delete it. With several Entities selected, right-click one of them to delete the whole selection. Analysts only get **Open**.

### 4. Upload Evidence

1. Open **Evidence**.
2. Click **Upload Evidence**.
3. Select the **Destination Folder**.
4. Choose files or drop them into the upload dialog (up to 10 files per upload).
5. Optionally add a **Category** and **Description**.
6. Click **Upload**.

![Upload Evidence dialog](images/evidence-upload.png)

Wait for the upload to finish, then confirm that the Evidence appears in the Case.

Right-click a folder to create a subfolder, upload files into it, rename or delete it. Right-click a file to open its preview, rename or delete it, extract its metadata or copy its hash. The row's **⋮** button shows the same list. With several items selected, right-click one of them to delete the whole selection. The menu only shows what your role allows.

## Run a Plugin or Hunt

### Plugins

1. Select the intended active Case.
2. Open **Plugins**.
3. Choose a Plugin and read its parameter requirements.
4. Configure any required provider API key (for example Shodan, VirusTotal, or People Data Labs). Administrators manage these under **Admin** > **API keys**.
5. Enter the parameters.
6. Turn on **Save to case evidence** if the Plugin offers it and you want it.
7. Click **Execute Plugin**.

![Plugins page with DNS Lookup expanded](images/plugins.png)

For an initial example, use DNS Lookup with a domain you are authorized to investigate. Leave **Nameservers** empty to use the server's own resolver. Custom nameservers must be public IP addresses, such as `1.1.1.1` or `8.8.8.8`. Private, loopback and other internal addresses are rejected.

The results open in a dialog as soon as the execution is accepted. Leaving the page does not cancel accepted work. To reopen an execution, click it in the **History** tab of the Plugins page or in the Case’s **Plugins & Hunts** tab. Each row shows the target, status, start time and duration. Queued or running executions can be cancelled from their row, or from its right-click menu.

### Hunts

Hunts run a sequence of investigation steps.

1. Select the intended active Case.
2. Open **Hunts** (not shown to Analysts).
3. Choose a Hunt.
4. Review its parameters and required provider keys.
5. Click **Execute Hunt**.

![Hunt Management page](images/hunts.png)

Hunts also run asynchronously. Required step failures can produce a partial outcome with retained results.

### Progress, cancellation, and failures

On a Hunt’s execution page, click **Cancel Hunt** to stop it. Navigating away is not cancellation, and a cancellation request may take time to finish.

Failed or cancelled work may retain partial output. Review it before starting another execution, especially if the first run might already have contacted an external provider.

## Strixy (work in progress)

Strixy is an AI case assistant, opened from **Strixy** in the sidebar. An administrator configures the provider, model, and API key under **Admin** > **Strixy** (or via the environment variables listed in `.env.example`). If you set `OPENAI_COMPATIBLE_API_KEY` in the environment, also set `OPENAI_COMPATIBLE_BASE_URL` to the same base URL you enter under **Admin** > **Strixy**. The key is only sent to that URL. Local models must be reachable from the plugin-worker container, so use a LAN or tailnet IP rather than `localhost`.

Right-click the Strixy header for the same conversation actions as its **⋯** button: export, reanalyze and delete. Click **Share** in the header to share the conversation or see its shared snapshots. To share the conversation through a particular message, click the share icon on the name line above it, or right-click that line. The message text itself keeps the browser's menu, so you can copy it.

## Next steps

- [[Browser Extension]] — capture web pages as Evidence.
- [[Upgrading and Backup|Upgrading-and-Backup]] — keep your installation current.
- [[Troubleshooting]] — service logs and common problems.
