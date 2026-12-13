# Signing in to an AWS AgentCore Bot

**Proposed experience for [OpenBot #3908](https://github.com/CopilotKit/OpenBot/pull/3908).** These mockups use example settings and a fictional expense report. The PR only describes the API.

## I’m adding the Bot

The customer or AWS field engineer deploys the agent. For example, a customer can assemble the Python [`strands-harness`](https://github.com/strands-agents/harness-sdk/blob/main/harness-py/README.md) and serve it on an **AgentCore Runtime**. The endpoint must already stream [AG-UI](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-agui.html) over server-sent events (SSE) and accept the person’s JWT access token. Other AG-UI frameworks use exactly the same form.

Open **New Bot**, give the Bot a name and instructions, then choose who can see it. **Private** is the default. For this example, choose **Public** so everyone in the organization can find Expense Review. Each person still needs permission to use the Runtime.

Choose **AWS AgentCore** to open the AWS settings. Choose **Bring your own agent** for the existing generic connection with an optional fixed key.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="choice-dark.png">
  <img width="712" alt="The New Bot sheet shows AWS AgentCore beside the existing Bring your own agent option." src="choice-light.png">
</picture>

[Light](choice-light.png) · [Dark](choice-dark.png)

The person setting up the Bot looks up the AWS settings once. Strands needs no extra fields. Leave the model ID, inference limits, IAM role and container with the deployment owner. The Runtime session ID and per-Bot UI catalog stay outside sign-in. **Copy setup prompt** gives a coding agent the [read-only lookup instructions](#copy-setup-prompt). Ask the app owner for any settings you can’t verify.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="setup-dark.png">
  <img width="712" alt="The setup form accepts the Runtime, sign-in settings and optional audience. Copy the redirect URI before signing in." src="setup-light.png">
</picture>

[Light](setup-light.png) · [Dark](setup-dark.png) · [Rejected scope](rejected-light.png) ([dark](rejected-dark.png))

| Field | Where to look |
| --- | --- |
| Runtime ARN, Region and endpoint qualifier | Amazon Bedrock AgentCore → Agent Runtimes → runtime → [Endpoints](https://docs.aws.amazon.com/cli/latest/reference/bedrock-agentcore-control/list-agent-runtime-endpoints.html). Use the [Runtime ARN](https://docs.aws.amazon.com/bedrock-agentcore-control/latest/APIReference/API_GetAgentRuntime.html) and the endpoint name, or paste the [HTTPS invocation URL](https://docs.aws.amazon.com/bedrock-agentcore/latest/APIReference/API_InvokeAgentRuntime.html). Confirm the Region derived from the ARN. Keep a named endpoint if selected. OpenBot shows DEFAULT when the qualifier is omitted. |
| Issuer or discovery URL | Open the Runtime’s **Authentication** settings and find the [inbound JWT authorizer](https://docs.aws.amazon.com/cli/latest/reference/bedrock-agentcore-control/get-agent-runtime.html). The issuer can differ from the browser login domain. |
| Client ID, scopes and optional binding | Ask the Runtime owner for the approved public client and minimum access. For Cognito, check **User pools → pool → App clients → client → Login pages** and the [app client settings](https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/describe-user-pool-client.html). Only add a resource or audience when the deployment requires and supports it. |
| Redirect URI | Copy it from the selected OpenBot server. The app owner registers it under **Allowed callback URLs**. Cloud and Desktop connected to that Cloud server share the HTTPS address. Local Desktop uses its own loopback address. Cognito allows the [loopback port to change](https://docs.aws.amazon.com/cognito/latest/developerguide/authorization-endpoint.html). Keep the host and path exactly as shown. Start over if you switch servers during sign-in. |

### Which AWS address works?

| What the owner has | What to do |
| --- | --- |
| A `runtime/` ARN with AG-UI over SSE and JWT access | Use **AWS AgentCore**, including for a customer-hosted Strands Harness. |
| A `runtime/` ARN with a custom JSON handler | Ask the deployment owner to provide an AG-UI adapter. |
| A Runtime that only accepts IAM-signed requests | Ask for approved JWT access. IAM signing needs a separate integration. |
| A `harness/` ARN | Ask for a compatible **Runtime ARN**. The AWS-managed [InvokeHarness API](https://docs.aws.amazon.com/bedrock-agentcore/latest/APIReference/API_InvokeHarness.html) has its own message format, event stream and session-bound tool results. It needs a separate adapter. |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="managed-dark.png">
  <img width="712" alt="An AWS-managed harness ARN prompts the creator to request a compatible Runtime ARN." src="managed-light.png">
</picture>

[Light](managed-light.png) · [Dark](managed-dark.png)

### Verify the connection

Choose **Sign in and create Bot**. On Cloud, sign in to the provider in a new tab. Desktop opens the system browser, including when connected to Cloud. Return to OpenBot. OpenBot sends a test message without tools and creates the Bot only when the Runtime completes the reply. A failed change leaves an existing connection in place. Canceling leaves the setup available to retry. A rejected setting identifies what to correct. The Runtime must already serve [AG-UI](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-agui.html) and be reachable from the OpenBot server.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="ready-dark.png">
  <img width="712" alt="After verification, the Bot is ready and opens for the creator." src="ready-light.png">
</picture>

[Light](ready-light.png) · [Dark](ready-dark.png)

### Initial Bot definition

`POST /api/v2/organizations/{organizationId}/agentcore/sign-ins` starts a draft. The creator fills in a form. This is the request OpenBot would send for the example above.

```json
{
  "newBot": {
    "name": "Expense Review",
    "title": "AWS AgentCore",
    "roleDescription": "Check expense reports against our travel policy. Flag missing receipts and explain what to do next.",
    "visibility": "public"
  },
  "configuration": {
    "runtime": {
      "arn": "arn:aws:bedrock-agentcore:us-east-1:123456789012:runtime/ExpenseReview-0123456789",
      "region": "us-east-1",
      "qualifier": "Preview"
    },
    "issuer": "https://cognito-idp.us-east-1.amazonaws.com/us-east-1_Example",
    "clientId": "exampleclient",
    "scopes": [
      "openid",
      "expenses/invoke"
    ]
  }
}
```

`newBot` holds the OpenBot profile. The form supplies the subtitle and maps Instructions to `roleDescription`. `configuration` points to the existing AWS deployment. The server derives the callback from its public address and the verified issuer. Credentials stay outside both objects.

The required connection fields are `runtime`, `issuer`, `clientId` and a nonempty list of `scopes`. The structured Runtime includes the confirmed Region. Omit `binding` unless the issuer and deployment require exactly one of `resource` or `audience`. Enter the issuer manually before requesting the callback. The ARN does not identify the agent framework. The same draft works for a customer-hosted Strands Harness without a `harness` field.

After browser sign-in, the originating session calls `POST /api/v2/organizations/{organizationId}/agentcore/sign-ins/{signInId}/finish`. Only a successful authenticated AG-UI test can create the Bot. The final result looks like this.

```json
{ "status": "connected", "botId": "agent_9b1c6f0e-7f0e-4c1e-9d55-2f4a8c1b6e21" }
```

A teammate with access starts their own sign-in by sending just `{"botId":"agent_9b1c6f0e-7f0e-4c1e-9d55-2f4a8c1b6e21"}` to the first address. This connects them to the same Bot without granting access to the creator’s account.

## Someone shared a Bot with me

1. Open **Expense Review** and choose **Sign in**. OpenBot shows the site that will ask you to sign in.
2. In your browser, use the account your organization approved for this Bot. The organization may use its usual single sign-on or a separate account in a Cognito user pool. If you don’t know which account to use, ask the Bot owner. OpenBot won’t ask for AWS access keys or a bearer token. You don’t need AWS CLI access.
3. Return to OpenBot. It checks the connection by asking the Runtime to finish a test message with no tools. Once it succeeds, send your first message.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="people-dark.png">
  <img width="1020" alt="A shared Bot prompts for sign-in and waits while the person signs in through their browser." src="people-light.png">
</picture>

[Light](people-light.png) · [Dark](people-dark.png) · [Canceled sign-in](canceled-light.png) ([dark](canceled-dark.png))

### What happens next time?

OpenBot renews access in the background. The person who shared the Bot keeps their own connection. You use yours, including for a routine that runs as you. The Bot’s existing tool permissions and approvals still apply.

If the provider ends your authorization, choose **Reconnect** in the same conversation. A routine that needs your sign-in stops and points you to the same connection. A temporary provider outage calls for trying again later.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="chat-dark.png">
  <img width="1020" alt="The same chat before and after authorization ends. The conversation stays visible and Reconnect replaces the message box." src="chat-light.png">
</picture>

[Light](chat-light.png) · [Dark](chat-dark.png) · [Connection ended in Setup](expired-light.png) ([dark](expired-dark.png))

**Expense Review → Setup → AWS AgentCore** shows the status of your connection. **Disconnect** removes your access through this connection and keeps the Bot, its conversations and everyone else’s connections.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="profile-dark.png">
  <img width="630" alt="The connection page shows Connected, Disconnect and the selected Runtime endpoint." src="profile-light.png">
</picture>

[Light](profile-light.png) · [Dark](profile-dark.png)

## Copy setup prompt

```text
Help me connect an existing AWS AgentCore Runtime to OpenBot. Use my existing authenticated AWS access for read-only lookups. Do not create or change anything, invoke the Runtime or sign me in. Never ask me for credentials or print secrets, tokens, passwords, raw AWS responses or environment contents.

Find the intended Runtime and Region. If more than one fits, ask which one to use. Look under Amazon Bedrock AgentCore → Agent Runtimes → runtime → Endpoints and Authentication. Find the Runtime ARN and selected endpoint name, not an endpoint ARN or session URL. Keep a named endpoint. Use DEFAULT only when no qualifier was selected. Check that the selected version serves AG-UI and has inbound JWT authorization. Confirm it streams AG-UI over SSE and accepts a person's JWT access token. A customer-hosted Python strands-harness uses the same fields as any compatible framework. If it serves custom JSON, report the need for a customer-side AG-UI adapter. If it only accepts IAM signing, ask for approved JWT access. For a harness/ ARN, explain that it identifies an AWS-managed harness and ask for a compatible runtime/ ARN. Do not infer a framework from an ARN. Check whether the OpenBot server can reach the deployment or say what is unverified.

From the JWT authorizer, identify the approved issuer or discovery URL, client ID, required scopes, and any audience or custom claim requirements. Use the issuer's metadata, even if the browser sign-in domain differs. For Cognito, use the pool and Region from the issuer. Open Amazon Cognito → User pools → pool → App clients → client → Login pages. Verify a public client, authorization code, S256 PKCE support and the minimum scopes needed. Do not infer that an audience parameter is required from client_id. Suggest only one of resource or audience, and only if the issuer supports it and the Runtime requires it. Otherwise omit both. Explain where the app owner adds the exact OpenBot redirect URI to Allowed callback URLs.

Use these read-only commands when available. Resolve the variables from the selected deployment. Check the live version of a named endpoint if it differs from the latest version.

aws bedrock-agentcore-control list-agent-runtimes --region "$agentcore_region" \
  --query 'agentRuntimes[].{name:agentRuntimeName,id:agentRuntimeId}'
aws bedrock-agentcore-control list-agent-runtime-endpoints \
  --agent-runtime-id "$agentcore_runtime_id" --region "$agentcore_region" \
  --query 'runtimeEndpoints[].{qualifier:name,version:liveVersion,status:status}'
aws bedrock-agentcore-control get-agent-runtime \
  --agent-runtime-id "$agentcore_runtime_id" --region "$agentcore_region" \
  --agent-runtime-version "$agentcore_live_version" \
  --query '{arn:agentRuntimeArn,protocol:protocolConfiguration.serverProtocol,authorizer:authorizerConfiguration.customJWTAuthorizer}'
aws cognito-idp describe-user-pool-client \
  --user-pool-id "$agentcore_user_pool_id" --client-id "$agentcore_app_client_id" --region "$agentcore_idp_region" \
  --query 'UserPoolClient.{client:ClientId,public:ClientSecret==`null`,callbacks:CallbackURLs,enabled:AllowedOAuthFlowsUserPoolClient,grants:AllowedOAuthFlows,scopes:AllowedOAuthScopes,rotation:RefreshTokenRotation}'

If access is missing or you cannot identify the approved client, name the exact console screen and field or the question for the app owner. Return only the Runtime ARN, Region, qualifier, issuer or discovery URL, public client ID, scopes, optional resource or audience, and any missing prerequisites. I will sign in through OpenBot.
```
