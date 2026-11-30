---
uid: AIAgent_App_Agent
description: "Discover the DataMiner App Agent, an AI agent that builds static web apps that run inside DataMiner, and find out what you need to get started."
---

# DataMiner App Agent

The DataMiner App Agent is an AI agent from the [AI Agent marketplace](xref:AIAgentMarketplace) that builds custom web applications that run inside DataMiner. You describe the app you need in plain language, and the agent sets up the project, finds the right DataMiner data, implements the user interface, tests it, and produces a build that you can copy to your DataMiner Agent.

The agent is included in the `dataminer-apps` plugin. In your AI client, it is listed as *DataMiner App Agent* (agent ID `dataminer-app-builder`).

> [!IMPORTANT]
> The agent is experimental. You remain responsible for reviewing and testing all generated work before you use it in a production environment.

## What the agent builds

The agent builds **static frontend applications** that consist of HTML, CSS, JavaScript, and other static assets. React is the default, but you can use other client-side technologies, such as Vue, Svelte, or vanilla JavaScript, provided they do not rely on server-side rendering. These apps:

- Are hosted by the DataMiner web server itself, so no extra server, backend, proxy, or Node.js runtime is needed on the DataMiner Agent.
- Use the existing DataMiner sign-in page and the permissions of the signed-in user.
- Retrieve data from the DataMiner System and can perform actions by executing Automation scripts, including interactive Automation scripts. They can also query [custom ad hoc data sources](xref:GQI_Ad_hoc_data_sources), allowing access to additional data sources.
- Use DataMiner styling, so that they look and feel like other DataMiner apps.
- Come with automated end-to-end tests.

Typical use cases are operator screens, overviews with a very specific layout or interaction, wizards, and apps that combine data from several sources in one view. The following detailed walkthroughs are available:

- [Building an app from scratch](xref:AIAgent_App_Agent_Example_From_Scratch)
- [Replacing an existing low-code app](xref:AIAgent_App_Agent_Example_Replace_LCA)
- [Replacing a Visual Overview](xref:AIAgent_App_Agent_Example_Replace_Visio)
- [Integrating the DataMiner Assistant into an app](xref:AIAgent_App_Agent_Example_Assistant)

> [!TIP]
> If a [low-code app](xref:Application_framework) can meet your needs, that is often the easier option to build and maintain. Use the App Agent when you need a layout, interaction, or user experience that is hard to achieve with the low-code tools.

## Prerequisites

To use the DataMiner App Agent, you need:

- A supported AI client with the `dataminer-apps` plugin installed. See [Installing the agent](#installing-the-agent).
- A DataMiner System running DataMiner 10.5.0 or higher.
- [DataMiner Intelligence enabled](xref:Intelligence_Getting_Started#enabling-dataminer-intelligence) on the DataMiner System. The agent uses it to discover the data your app needs.
- [Node.js](https://nodejs.org/en/download) (LTS version) and [Git](https://git-scm.com/install/) installed on the machine where you run the AI client.
- A DataMiner user account that the agent can use to discover data.
- Access to the file system of the DataMiner Agent if you use the manual [deployment procedure](xref:AIAgent_App_Agent_Deploying).

## Installing the agent

1. Install a supported AI client, such as Visual Studio Code with GitHub Copilot, Claude Code, Cursor, or OpenAI Codex.

1. Register the following marketplace source in your AI client, as described under [Getting started](xref:AIAgentMarketplace#getting-started):

   ```text
   https://github.com/SkylineCommunications/agent-marketplace.git
   ```

1. Install the `dataminer-apps` plugin.

1. Check that *DataMiner App Agent* is available in the agent picker of your AI client.

## Next steps

- [Using the App Agent](xref:AIAgent_App_Agent_Using): The workflow of a typical session with the agent.
- [Best practices](xref:AIAgent_App_Agent_Best_Practices): Tips for good prompts and reliable results.
- [How it works](xref:AIAgent_App_Agent_How_It_Works): A short technical explanation of the apps the agent builds.
- [Deploying an app](xref:AIAgent_App_Agent_Deploying): How to add the app to your DataMiner System, and the current limitations.
