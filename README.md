# Hermes Agent + Workspace UI (Coolify Production Stack)

A production-ready, one-click Docker Compose stack to seamlessly deploy the [Hermes Agent](https://github.com/NousResearch/hermes-agent) and the [Hermes Workspace UI](https://github.com/outsourc-e/hermes-workspace) on **Coolify**.

Created and maintained by [Romdix](https://github.com/romdix) AI Automation Agency.

## 🌟 Why use this stack?
Deploying the Workspace UI alongside the Hermes Agent often leads to SvelteKit `500 Internal Server Errors` due to internal networking restrictions, mismatched API tokens, and Linux `EACCES` permission blocks. 

This stack solves all of that out of the box:
* **Unified Networking:** All containers talk securely over a localized Docker bridge.
* **Auto-Initialization:** Includes a lightweight `busybox` init-container that fixes folder ownership dynamically, meaning you never have to run the UI as an insecure `root` user.
* **Locked-Down Gateway:** Pre-configured for production (`GATEWAY_ALLOW_ALL_USERS=false`) so your LLM credits aren't drained by unauthorized Telegram/Discord users.

## 🚀 Deployment Guide (Coolify)

1. Open your Coolify Dashboard.
2. Navigate to your Project / Environment.
3. Click **+ New Resource** -> **Docker Compose**.
4. Copy the contents of `docker-compose.yml` from this repository and paste it into the Coolify configuration text box.
5. Click **Save**.

### Required Environment Variables
Before clicking Deploy, navigate to the **Environment Variables** tab in Coolify and add your secure keys. Coolify will automatically inject them into the necessary containers.

| Variable Name | Description | Example |
| :--- | :--- | :--- |
| `HERMES_BRIDGE_KEY` | The internal master password the UI uses to securely talk to the Agent. | `my_secure_random_string_123` |
| `WORKSPACE_PASSWORD` | The password you will type into your browser to log into the UI. | `admin_password_123` |
| `OPENROUTER_API_KEY` | Your primary LLM provider key (or use `OPENAI_API_KEY`, etc.) | `sk-or-v1-...` |

### Setting up the Domain
1. In Coolify, go to the configuration for the `hermes-workspace` service.
2. Add your custom domain (e.g., `https://hermes.youragency.com`).
3. Ensure the port is mapped to `3000`.
4. Click **Deploy / Restart**.

*Note: You will see the `workspace-init` container show up as "Exited (0)". This is intentional. It runs once to set folder permissions and goes to sleep to save server resources.*

## 📱 Adding Telegram / WhatsApp Bots
You do **not** need to edit the compose file to add messaging integrations. Simply add the following to your Coolify **Environment Variables** tab and restart:

* `TELEGRAM_BOT_TOKEN=your_botfather_token_here`
* `TELEGRAM_ALLOWED_USERS=your_numeric_telegram_id` *(Comma separated for multiple team members)*

By defining allowed users, you ensure your agency operations remain secure.

---
*Built with ❤️ by Romdix.*
