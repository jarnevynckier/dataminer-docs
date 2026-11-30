---
uid: AIAgent_App_Agent_Deploying
description: "Deploy an app built with the DataMiner App Agent to your DataMiner System, add it to the landing page, and learn about the current limitations."
---

# Deploying a DataMiner App Agent app

When the [DataMiner App Agent](xref:AIAgent_App_Agent) has finished a build, it tells you the name of the **build folder** in your workspace, e.g., `site-overview`. That folder contains everything the app needs. This page explains how to add it to your DataMiner System.

> [!NOTE]
> DataMiner web apps 10.7.1 is scheduled to introduce *Add* > *Upload App* on the landing page. The [10.7.1 preview release notes](xref:Web_apps_Feature_Release_10.7.1) also list planned main-release updates. Upload requires a ZIP package with an `App.info.json` file and uses a different hosting and authentication model. Check the release notes and verify that your app is compatible before using this option. The steps below describe the manual `Public` folder deployment.

> [!WARNING]
> The direct deployment and sign-in instructions below depend on the app's authentication implementation. DataMiner web apps 10.7.1 changes the `DMAConnection` cookie and authentication flow. Test and adapt the app for your version before deployment; copying or uploading an existing build does not by itself make it compatible.

## Step 1: Check the build folder

Before you deploy, check the build folder in your workspace:

- It contains an `index.html` file at the top level, together with an `assets` subfolder.
- It only contains static files (HTML, JavaScript, CSS, fonts, and images).
- Its name is the same as the name in the app's base path. Open `vite.config.ts` in the project and check the `base` setting. For example, for the folder `site-overview`, the setting must be:

  ```ts
  base: '/public/site-overview/',
  ```

> [!IMPORTANT]
> If the folder name on the DataMiner Agent and the `base` setting do not match, the app loads a blank page because the browser cannot find its JavaScript and CSS files. Do not rename the folder after the build. To change the name, ask the agent to rebuild the app with the new name.

## Step 2: Copy the build folder to the DataMiner Agent

1. Connect to the DataMiner Agent, e.g., using Remote Desktop.

1. Copy the complete build folder to `C:\Skyline DataMiner\Webpages\Public`.

   For example, the result should be `C:\Skyline DataMiner\Webpages\Public\site-overview\index.html`.

1. Check that the build is available on every DataMiner Agent users can connect to. See the synchronization note below.

> [!NOTE]
> **Cluster deployment and synchronization:** From DataMiner 10.5.10/10.6.0 onwards, `Webpages\Public` is synchronized between Agents in a cluster, so a build copied to one Agent can be synchronized to the others. Earlier versions require a separate copy on each Agent. A later issue affecting this synchronization was fixed in 10.5.0 [CU17]/10.6.0 [CU5]/10.6.8. Check the applicable version and verify that the build is available on each Agent before users connect. See [DataMiner folder synchronization](xref:Overview_of_the_different_subfolders) and the [fix details](xref:General_Feature_Release_10.6.8).

## Step 3: Open the app

Open the app via the DataMiner sign-in page, using the following URL:

```text
https://<dma>/auth/?url=%2Fpublic%2F<build-folder>%2Findex.html
```

For example:

```text
https://my-dma/auth/?url=%2Fpublic%2Fsite-overview%2Findex.html
```

In this URL, `%2F` is the encoded form of `/`. After you sign in, DataMiner opens the app.

> [!NOTE]
> If you open `https://<dma>/public/<build-folder>/index.html` directly without being signed in, the app has no session and redirects you to the sign-in page. Share the sign-in URL above with your users.

## Step 4 (optional): Add the app to the DataMiner landing page

Apps copied to the `Public` folder do not appear on the [DataMiner landing page](xref:Accessing_the_web_apps#dataminer-landing-page) by themselves.

> [!WARNING]
> As a workaround, you can create a low-code app that shows your app full screen. This requires disabling web component isolation, which lowers browser security. Only use this approach for trusted app content and only when isolation must be disabled.

1. On the DataMiner landing page, [create a new low-code app](xref:Creating_custom_apps), and give it the same name as your app.

1. In the edit mode of the low-code app, add a [web component](xref:DashboardWeb) to the page, and resize it so that it fills the entire page.

1. In the *Settings* pane of the web component, configure the following settings:

   - *Type*: `Webpage`.
   - *URL*: The relative URL of your app, e.g., `/public/site-overview/index.html`.
   - *Isolate* (or *Open in sandbox* in older DataMiner versions): Disabled. This option is available for files in `Webpages\Public` from DataMiner 10.4.0 [CU19]/10.5.0 [CU7]/10.5.10 onwards. See [Web component settings](xref:DashboardWeb).

   The low-code app and the embedded app can share the signed-in session when the app supports the DataMiner version's authentication flow. Test this on your system.

1. In the web component's *Layout* tab, set both *Margin* and *Padding* to `0 px` in the *Spacing* section to remove gaps around the embedded app.

1. Leave the [header bar](xref:LowCodeApps_header_config) of the page disabled, so that only the header of your own app is shown.

1. Configure who can see the app with the [security settings](xref:LowCodeApps_security_config) of the low-code app.

1. Publish the low-code app.

Users can now open your app from the landing page. To place it in a specific section of the landing page, see [Organizing the apps on the landing page in sections](xref:LowCodeApps_organizing_landing_page).

## Updating an app

1. Ask the agent for the change, and wait until the new build is ready and the tests pass.

1. Optionally, make a copy of the current folder on the DataMiner Agent, so that you can roll back if needed.

1. Replace the contents of the folder in `C:\Skyline DataMiner\Webpages\Public` with the contents of the new build folder. Verify synchronization on every Agent, or update each Agent separately on versions without `Public` folder synchronization.

1. Reload the app in the browser. If you still see the old version, clear the browser cache or press Ctrl+F5.

## Removing an app

1. Delete the build folder from `C:\Skyline DataMiner\Webpages\Public` and verify that it is removed from every Agent. On versions without `Public` folder synchronization, delete it separately on each Agent.

1. If you added the app to the landing page, also [delete the low-code app](xref:Deleting_custom_apps) that shows it.

## Current limitations

The following limitations apply to the manual `Public` folder deployment described above.

- **Manual deployment**: Copy the build folder to the DataMiner Agent. Check synchronization across the cluster as described in [step 2](#step-2-copy-the-build-folder-to-the-dataminer-agent). For the separate upload option planned for web apps 10.7.1, check the package and compatibility requirements in the [release notes](xref:Web_apps_Feature_Release_10.7.1).

- **No native landing page entry for a manual deployment**: To show an app copied to `Public` on the landing page, wrap it in a low-code app as described in [step 4](#step-4-optional-add-the-app-to-the-dataminer-landing-page).

- **Public folder**: All files in the `Public` folder can be downloaded without signing in. The data the app shows is protected by the user's session, but the app code itself is not. Never put secrets or sensitive data in the app code.

- **Sign-in URL**: Users need to open the app via the `/auth/?url=` sign-in URL or via a low-code app. Opening the `index.html` file directly only works if the user is already signed in.

- **Fixed folder name**: The folder name on the DataMiner Agent must match the base path the app was built with.

- **No version management**: DataMiner does not keep track of versions of the app. Use version control for the source, and keep a copy of the previous build folder if you want to be able to roll back.

- **Server-side items**: The agent only builds the frontend. Automation scripts, connectors, ad hoc data sources, and DOM definitions that the app uses must be created and deployed separately.
