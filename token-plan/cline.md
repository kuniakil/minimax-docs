> ## Documentation Index
> Fetch the complete documentation index at: https://platform.minimax.io/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Cline

> Use the latest MiniMax M-series models for AI programming in Cline.

<div style={{background:"#fffbeb",borderLeft:"4px solid #d97706",padding:"12px 16px",borderRadius:"6px",margin:"16px 0"}}>[**Cline**](https://github.com/cline/cline) is an open-source autonomous AI coding agent with approval workflows for IDE and terminal.</div>

## Install Cline

1. Open VS Code, click the **Extensions** icon in the left activity bar, and search for "Cline".
2. Click the **"Install"** button to add the extension. After installation, you may need to restart VS Code.

<img src="https://filecdn.minimax.chat/public/88a5d275-752a-4848-8692-3d3e18bae32b.png" width="80%" />

3. Once installed, the Cline icon will appear in the left activity bar.

<img src="https://filecdn.minimax.chat/public/72cea152-c1c0-4c7a-b6ca-d9908a8a9c01.png" width="60%" />

<Warning>
  If you already have Cline installed, please upgrade to version 3.47.0 or higher, and restart both the extension and VS Code to ensure proper functionality.
</Warning>

## Configure MiniMax API

<Warning>
  **Important: Clear Anthropic Environment Variables Before Configuration**

  Before configuring, ensure you clear the following Anthropic-related environment variables to avoid conflicts with MiniMax API:

  * `ANTHROPIC_AUTH_TOKEN`
  * `ANTHROPIC_BASE_URL`
</Warning>

1. Click **Use your own API Key** to open Cline's configuration page.

2. Under **API Provider**, select **MiniMax**.

3. In **MiniMax Entrypoint**, select the appropriate endpoint based on your location (for international users, select `api.minimax.io`; for users in China, select `api.minimaxi.com`)

4. In **MiniMax API Key**, enter your **API Key**.

5. Click **Done** in the top-right corner to save the configuration.

6. Enable the **"Edit"** option box in **"Auto-approve"** section and start using **"MiniMax-M3"** for development.
