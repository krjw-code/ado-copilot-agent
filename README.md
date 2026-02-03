# ADO Assistant - Azure DevOps Agent for M365 Copilot

A Microsoft 365 Copilot declarative agent that enables natural language interactions with Azure DevOps. Query, create, and update work items directly through M365 Copilot.

## Features

- **Query Work Items**: Search for bugs, tasks, user stories, and other work items using natural language
- **Create Work Items**: Create new work items by describing what you need
- **Update Work Items**: Modify existing work items through conversational commands
- **Multi-tenant Support**: Works with your organization's Azure DevOps instance via OAuth

## Prerequisites

- [Node.js](https://nodejs.org/) (versions 18, 20, or 22)
- [Microsoft 365 account for development](https://docs.microsoft.com/microsoftteams/platform/toolkit/accounts)
- [Microsoft 365 Agents Toolkit VS Code Extension](https://aka.ms/teams-toolkit) v5.0.0+
- [Microsoft 365 Copilot license](https://learn.microsoft.com/microsoft-365-copilot/extensibility/prerequisites#prerequisites)
- Azure DevOps organization with appropriate permissions
- Backend API service deployed (see [Backend Setup](#backend-setup))

## Setup

### 1. Clone and Configure

```bash
git clone <repository-url>
cd AdoAssistant-v3
```

### 2. Environment Configuration

Copy the example environment file and configure your values:

```bash
cp env/.env.dev.example env/.env.dev
```

Edit `env/.env.dev` with your configuration:

| Variable | Description |
|----------|-------------|
| `TEAMS_APP_ID` | Your Teams app ID (generated during provisioning) |
| `OAUTH_REGISTRATION_ID` | OAuth registration ID from Teams Developer Portal |
| `TEAMS_APP_TENANT_ID` | Your Azure AD tenant ID |
| `API_SERVER_URL` | Your backend API endpoint URL |
| `PUBLISHER_EMAIL` | Contact email for the plugin |

### 3. OAuth Registration

1. Go to [Teams Developer Portal](https://dev.teams.microsoft.com) → Tools → OAuth client registration
2. Create a new registration with:
   - **Client ID**: Your Azure AD app client ID
   - **Client Secret**: Your Azure AD app client secret
   - **Authorization endpoint**: `https://login.microsoftonline.com/{tenant-id}/oauth2/v2.0/authorize`
   - **Token endpoint**: `https://login.microsoftonline.com/{tenant-id}/oauth2/v2.0/token`
   - **Scope**: `api://{client-id}/access_as_user`
3. Copy the registration ID to `OAUTH_REGISTRATION_ID` in your `.env.dev` file

### 4. Run Locally

1. Open in VS Code with Microsoft 365 Agents Toolkit extension installed
2. Sign in with your Microsoft 365 account in the Agents Toolkit panel
3. Select `Preview Local in Copilot (Edge)` or `Preview Local in Copilot (Chrome)` from the launch configuration
4. Select your declarative agent from the Copilot app
5. Start chatting with your Azure DevOps data

## Backend Setup

This agent requires a backend API service that:
- Accepts OAuth tokens from M365 Copilot
- Connects to Azure DevOps using the On-Behalf-Of (OBO) flow
- Processes natural language queries via Semantic Kernel

The backend should expose a `/chat` endpoint matching the OpenAPI spec in `appPackage/apiSpecificationFile/openapi.yaml`.

## Project Structure

| Folder/File | Description |
|-------------|-------------|
| `appPackage/` | Application manifests and configurations |
| `appPackage/declarativeAgent.json` | Agent behavior and capabilities |
| `appPackage/manifest.json` | Teams app manifest |
| `appPackage/ai-plugin.json` | Plugin configuration with OAuth |
| `appPackage/apiSpecificationFile/` | OpenAPI specification |
| `appPackage/instruction.txt` | Agent system instructions |
| `env/` | Environment configuration files |
| `m365agents.yml` | Main Agents Toolkit project file |

## Example Prompts

- "Show me my bugs in the CopilotRollout project"
- "What tasks are assigned to me?"
- "Create a bug titled 'Login page not loading'"
- "Update bug 123 to resolved"
- "What's the status of user story 456?"

## Customization

### Modifying Agent Behavior

Edit `appPackage/instruction.txt` to customize how the agent responds to queries.

### Adding Conversation Starters

Edit `appPackage/declarativeAgent.json` to add suggested prompts that appear when users open the agent.

## Resources

- [Declarative agents for Microsoft 365](https://aka.ms/teams-toolkit-declarative-agent)
- [Extend Microsoft 365 Copilot](https://aka.ms/teamsfx-copilot-plugin)
- [Microsoft 365 Copilot extensibility samples](https://learn.microsoft.com/microsoft-365-copilot/extensibility/samples)

## License

[Add your license here]
