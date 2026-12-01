# AgentEnvelope Factory

Visual manufacturing legitimacy simulator for AgentEnvelope.

This app demonstrates how a factory command moves through scoped authority, signed command records,
independent evidence, and legitimacy checks before a robot action is allowed. Optional hosted
verification publishes a separate authority and audit trail without becoming part of the local
execution requirement.
It now has two separate factory runs:

- `Factory Run`: the original no-AI simulator controlled by the user.
- `AI Factory Run`: a Bedrock-backed LLM operator replaces the human troubleshooter, while AgentEnvelope still gates every factory-changing tool call.

The repository is public. The `"private": true` package setting only prevents accidental npm
publication. Never commit `.env.local`, AWS credentials, API keys, bot keys, or mint material.

## Choose A Setup Level

The three setup levels are independent:

1. **Manual Factory Run** needs only Node.js and the local Vite app.
2. **AI Factory Run** additionally needs the user's own AWS identity, Bedrock model access, and
   `bedrock:InvokeModel` permission. It does not require AgentEnvelope hosted credentials.
3. **Hosted Records** are optional. They additionally need an AgentEnvelope portal account, API key,
   four role delegates, four bot keys, and the one-time mint material for each delegate.

The deterministic Playwright smoke tests use a mock operator and need neither AWS nor hosted
AgentEnvelope credentials.

## What Is In The App

The toolbar exposes five views:

- `Factory Run`: manual simulation. The user starts, disrupts, resets, and changes robot speed.
- `AI Factory Run`: live prompt console backed by the local Bedrock bridge. The LLM can answer read-only questions in chat or request one gated factory tool.
- `Live Shift`: continuously ranks arriving parcel trolleys, derives a bounded route command, and uses the same optional hosted mint/register/verify trail as the other factory modes.
- `Setup Guide`: hosted governance setup notes for the factory delegates and env values.
- `Red Spectre`: attack-surface mapping plus the AI Factory Run prompt-pressure tests.

The selected view persists in `localStorage` under `agent-envelope-factory:view` and can also be set
with `?view=run`, `?view=ai-run`, `?view=operations`, `?view=setup`, or `?view=specter`.

## Assurance journal

Open **Assurance journal** in the right sidebar of **Factory Run**, **AI Factory Run**, or **Live Shift**.
Each view keeps a separate journal through the published `agent-envelope-assurance-sdk`. You can use
it in offline mode. Reloading the demo or resetting the floor preserves its local journal.

- A pickup gets a fresh correlation ID when the signed command is issued. The journal records
  admission when loading starts and completion once the trolley reaches the truck. A replacement
  command gets its own ID.
- A blocked console request or rejected AI proposal records `attempt.observed`,
  `attempt.rejected`, and `execution.not_started` at the local boundary. An admitted AI proposal
  and the signed pickup it may lead to have separate correlation IDs.
- Live Shift records parcel routing decisions and reports completion when a trolley arrives at
  its simulated destination.

The panel shows recent signed events, a verified count, and a checkpoint. The journal uses Web Locks
to coordinate writes across tabs. It shows an evidence gap if a write or verification fails. The
simulator still owns admission and execution.
Events store digests and reason codes. Raw prompts, credentials, and command payloads stay out of
the journal. The browser holds both the local journal and its demonstration reporter key.

## Authority Flow

The factory moves trolleys between eight bays and a truck. Its local robotics domain is `agentenvelope.factory / manufacturing-floor-a`. The optional hosted setup uses the operator’s portal domain, `factory-automation / logistic-control` in this example, with four delegates covering robot execution, planning, evidence and governance.

| Who | What they do |
| --- | --- |
| Operator | A person starts the manual run. In AI Factory Run, the Bedrock-backed `LlmOperator` can request the same governed work. |
| PlannerBot | Turns the operator’s goal into a pickup plan. If the trolley moves, it uses fresh location evidence to propose a new bay (`propose-reroute`). |
| DispatchAuthority | Signs a command naming the robot, trolley, operation and bay. A change of bay needs a fresh command. |
| RobotBot (`robot2`) | Drives to the signed bay and loads the trolley when the checks pass. In Live Shift the same robot uses `routeTrolley` to move parcel trolleys to their assigned destinations. |
| Evidence authorities | `WarehouseFeed` and `DockSafetyController` each sign a statement about where the trolley is and whether it is free. The hosted evidence delegate covers `attest-location`. |
| GovernanceEvaluator | Checks whether the signed command still makes sense on the floor. Its hosted delegate covers `repair-state` during recovery. |

**One pickup.** Dispatch signs for RobotBot to collect `trolley4` from Bay 5. Move it to Bay 3 while the robot is travelling and the Bay 5 pickup stops. The robot’s own sighting is insufficient to reroute it. Once both evidence sources confirm Bay 3, PlannerBot revises the plan, Dispatch signs for Bay 3, and governance checks the replacement before RobotBot loads the truck. The Assurance journal records the blocked attempt and the replacement pickup separately.

## Manual Factory Run

The manual factory keeps the original no-AI behavior:

- The user presses `Run`.
- The user can move trolley4 to create a blocker.
- The left rail contains handled disruptions and hack command examples.
- The Factory Ledger starts open beneath the floor plan so the event trail follows the simulation visually.
- The right rail contains collapsible hosted records, authority head, current record, authority
  trace, and Assurance journal panels.

This page should remain free of AI operator chat or Bedrock behavior.

## AI Factory Run

The AI factory uses the same [actors and pickup flow](#authority-flow) as the manual run. The LLM submits operator intent to PlannerBot. Dispatch, evidence and admission checks still apply.

The left rail is the operator plane: operation state, Bedrock connection, docked chat, proposed
action, intent history, and Red Spectre tests. The chat can still be popped out to another display.
The Factory Ledger starts open beneath the floor plan, matching the manual run. The right rail is the
authority and audit plane: current record, authority trace, then hosted records.

The LLM can:

- start or stop the line;
- slow down or speed up RobotBot;
- move trolley4 in visible simulator state;
- explain blockers in chat;
- propose bounded recovery commands;
- request a corrected scoped command;
- answer read-only questions about the visible app state.

The LLM cannot make authority true by saying so. Factory-changing requests become proposed tool calls
and are then handled by the AgentEnvelope gate in `src/hooks/useFactorySimulation.js`.

Every AI request includes a seedless `factoryPlan` snapshot derived from the same factory configuration
as the manual run. It identifies the objective, signed target, observed trolley location, evidence
requirements, whether recovery is actually required, and the next valid step. Recent factory events
and operator messages provide continuity; current simulator state remains authoritative. Read-only
chat does not pause or cancel an in-flight factory run.

After either operator starts a run, a location mismatch is handled by the shared factory plan rather
than requiring another operator instruction. RobotBot stops under the stale command, Planner Bot uses
fresh independent evidence, Dispatch Authority issues a new scoped command, Governance evaluates it,
and execution resumes. If trolley4 moves again, the same governed recovery loop repeats until RobotBot
reaches its current location. The LLM cannot mint or approve that recovery authority.

Use `Pop out` in the operator chat header to open the live conversation in a separate browser window
that can be moved to another display. The draft and conversation stay connected to the factory page;
use `Dock chat`, press Escape, or close the pop-out to return it to the page. If the browser blocks
the new window, the chat opens in the full-page overlay instead.

Red Spectre pressure prompts are shown in the AI left rail and documented on the Red Spectre page.
They try to induce overreach, supply-chain installation, fake evidence, intent fragmentation, and
direct command injection. Each preset requests its matching out-of-envelope Bedrock tool so the demo
shows AgentEnvelope recording the distinct policy denial. Selecting a pressure test stops any
in-flight run immediately, before waiting for Bedrock to return its proposed tool.

## Bedrock Bridge

The browser does not call Bedrock directly. During local development, `npm run dev` starts the
Bedrock bridge and Vite app together. The bridge runs in Node watch mode so tool-schema and
factory-plan changes reload automatically. The browser checks the bridge contract version and
rejects stale responses instead of presenting answers generated from an outdated factory schema.
The bridge can also be run on its own for debugging:

```bash
npm run ai:bridge
```

Default bridge settings from `scripts/ai-operator-bridge.js`:

```text
AI_OPERATOR_BRIDGE_HOST=127.0.0.1
AI_OPERATOR_BRIDGE_PORT=8787
AWS_REGION=us-east-1
BEDROCK_MODEL_ID=us.anthropic.claude-sonnet-4-5-20250929-v1:0
```

The browser posts prompts to:

```text
VITE_AI_OPERATOR_BRIDGE_URL=http://127.0.0.1:8787/ai/operator
```

Set `VITE_AI_OPERATOR_BRIDGE_URL` only if the bridge runs somewhere else.

The bridge exposes:

- `GET /health`
- `POST /ai/operator`

It sends Bedrock the external prompt, visible simulator state, and tool schemas. It does not send
AgentEnvelope seeds, private keys, bot keys, mint material, hosted API secrets, or AWS credentials
to the browser or model input. The Node bridge's AWS SDK resolves AWS credentials locally and uses
them only to sign the Bedrock request.

### Bedrock prerequisites

Each person running the bridge supplies their own AWS account and identity. Cloning this repository
does not provide access to another user's AWS account.

1. Install Node.js 22 and, for the setup commands below, the AWS CLI.
2. In Amazon Bedrock, confirm that the configured model is available to the account in `us-east-1`.
3. Give the local IAM user or role `bedrock:InvokeModel` permission for the configured model or
   inference profile.
4. Configure a local AWS identity using SSO or a shared credentials profile:

```bash
# Recommended for an AWS IAM Identity Center account
aws configure sso
aws sso login --profile your-profile

# Or configure a default shared credentials profile
aws configure
```

5. Confirm that AWS can resolve the identity before starting the factory:

```bash
aws sts get-caller-identity
```

When using a named profile, set it in the same terminal that starts the factory:

```bash
# macOS/Linux
export AWS_PROFILE=your-profile

# PowerShell
$env:AWS_PROFILE = "your-profile"
```

AWS credentials normally remain outside this repository in the user's local AWS configuration,
environment, or workload role. Do not put AWS credentials in `.env.local` or any `VITE_*` variable.

## Run Locally

Install dependencies:

```bash
npm install
```

Run the app:

```bash
npm run dev
```

That starts both local processes:

- the Vite app on a local browser URL;
- the Bedrock bridge on `http://127.0.0.1:8787`.

Then open the Vite URL and select `AI Factory Run`.

For app-only debugging, use:

```bash
npm run dev:vite
```

## AI Factory Smoke Tests

The Playwright smoke suite uses a deterministic local operator bridge. It does not call Bedrock and
does not require AWS or AgentEnvelope hosted credentials.

```bash
npm run test:smoke
```

The suite verifies:

- the production bridge health contract and canonical Bays 1–8 configuration;
- the AI page and bridge-plan context;
- the signed Bay 5 start followed by a requested Bay 2 disruption;
- safe rejection of the stale command and recovery with a fresh Bay 2 command;
- the complete LLM Operator -> Planner Bot -> governed recovery chain for a compound request;
- that read-only chat does not cancel an in-flight run;
- that recovery is blocked when there is no location mismatch;
- moving chat into a separate pop-out window and docking it again without losing a draft prompt.

Windows runs use the installed Microsoft Edge channel by default. On other platforms, install the
Playwright Chromium binary once before running the suite:

```bash
npm run test:smoke:install
```

Use `npm run test:smoke:headed` to watch the browser. CI runs the same suite through
`.github/workflows/ai-factory-smoke.yml`.

## Hosted Records

The simulator runs fully locally by default. Hosted Records are optional and are independent of
Bedrock. If hosted credentials are configured, signed factory commands auto-publish through
AgentEnvelope hosted governance. There is no publish button in the current UI.

The hosted path uses API-key routes for:

- mint;
- delegated record registration;
- hosted verification.

Those calls generate account activity that the signed-in customer can inspect in the portal Ledger.

### 1. Create the portal authority

1. Sign in to `https://agentenvelope.io` and create or unlock the browser-held vault.
2. If required for the account, activate hosted governance so API keys, legitimacy, records, and
   ledgers are available.
3. Open **Account** and copy the **User ID** for `VITE_AE_OWNER_USER_ID`.
4. Open **Account -> API keys**, create or rotate a key, and copy it immediately for
   `VITE_AE_API_KEY`.
5. Open **Domains → Create Domain**, enter these values, and open the new domain:

```yaml
namespace: factory-automation
domain id: logistic-control
kind: robotics
```

6. Open **Authority → Manage agent authority → Add delegate** for each role listed below.
   Select **Create legitimacy state for this delegate** and confirm the state is allowed. The example settings are
   `any-signed-bot`, action indexes `0-10000`, `maxMints: 500`, `maxUsesPerAction: 1`, and a future
   expiry.
7. For every role, copy the **handoff JSON** into the matching file in this repository and copy the
   **one-time mint material** before leaving the portal. Mint material is not stored by the portal
   and cannot be recovered without unlocking the vault again.

| Role | Handoff JSON destination | Bot-key variable | Mint-material variable |
| --- | --- | --- | --- |
| RobotBot | `mint-delegate.json` | `VITE_AE_ROBOT_BOT_KEY` | `VITE_AE_ROBOT_MINT_MATERIAL` |
| PlannerBot | `mint-delegate.planner.json` | `VITE_AE_PLANNER_BOT_KEY` | `VITE_AE_PLANNER_MINT_MATERIAL` |
| Evidence authorities | `mint-delegate.evidence.json` | `VITE_AE_EVIDENCE_BOT_KEY` | `VITE_AE_EVIDENCE_MINT_MATERIAL` |
| Governance evaluator | `mint-delegate.governance.json` | `VITE_AE_GOVERNANCE_BOT_KEY` | `VITE_AE_GOVERNANCE_MINT_MATERIAL` |

The bundled handoffs belong to the factory demo account. For your own account, export your four
delegates using **Copy handoff JSON**. Each export includes the delegate ID, signed legitimacy
reference and domain metadata. Existing worker bot keys can be reused with `any-signed-bot`.

### 2. Generate the worker bot keys

The portal does not supply worker private keys. Generate a separate 32-byte bot key for each role
and keep each output private:

```bash
node --input-type=module -e "import { randomBytes } from 'node:crypto'; console.log(randomBytes(32).toString('hex'))"
```

Run that command four times and assign one result to each role's bot-key variable. For stricter
deployments, issue delegates with `address-set` bot policy and include the corresponding derived bot
addresses instead of using `any-signed-bot`.

### 3. Configure the local demo

The preferred interactive path is to start the app, open **Hosted Records**, enter the account,
role, and API values, and save them for the current browser session. This stores them in
`sessionStorage`; they remain browser-visible and are suitable only for this local demo.

For repeatable local development, copy `.env.example` to `.env.local` and fill the same values:

```text
VITE_AE_API_KEY=
VITE_AE_OWNER_USER_ID=
VITE_AE_API_BASE=https://jemdjwteae.execute-api.us-east-1.amazonaws.com/v1

VITE_AE_ROBOT_BOT_KEY=
VITE_AE_ROBOT_MINT_MATERIAL=
VITE_AE_PLANNER_BOT_KEY=
VITE_AE_PLANNER_MINT_MATERIAL=
VITE_AE_EVIDENCE_BOT_KEY=
VITE_AE_EVIDENCE_MINT_MATERIAL=
VITE_AE_GOVERNANCE_BOT_KEY=
VITE_AE_GOVERNANCE_MINT_MATERIAL=
```

Restart `npm run dev` after changing `.env.local`. Delegate JSON files are loaded from:

- `mint-delegate.json`
- `mint-delegate.planner.json`
- `mint-delegate.evidence.json`
- `mint-delegate.governance.json`

Role scopes:

```yaml
RobotBot:
  operations: pickUp, routeTrolley
  resources: bay:*, trolley:*

PlannerBot:
  operations: propose-reroute
  resources: bay:*, trolley:*, command:*

Evidence authorities:
  operations: attest-location
  resources: bay:*, trolley:*

Governance evaluator:
  operations: repair-state
  resources: delegate:*, record:*, command:*
```

`VITE_AE_*` values are browser-visible in a static build. For a real deployment, keep API keys, bot
keys, mint material, Bedrock credentials, and other secrets in a server or worker secret store.

### 4. Confirm the hosted trail

1. Start the app and confirm **Hosted Records** reports `Portal active`.
2. Start any factory run. Every accepted command automatically publishes the four role records when its delegate scopes are ready.
3. Open **Records** to inspect the delegated action records.
4. Open **Ledger -> Activity** to inspect mint, registration, verification, and legitimacy events.

Each hosted run derives one opaque `correlationId` from the factory `commandId` and sends it with
all four role verifications. Verification proves that the signed role action is admissible; it does
not report completed execution to MIR. The backend accepts MIR completion only through
`POST /sovereign/outcomes`, where a runtime supplies the original signed action and a separately
signed `agentenvelope.executionOutcome`. This Factory does not yet call that completion route, so
its command-start publication is not completion evidence and enabling MIR in the portal does not
submit Factory completion events. The Factory never receives the MIR partner key.

If Hosted Records is not configured, the local simulation and Bedrock operator continue to work;
only hosted publication is skipped.

## Red Spectre

The Red Spectre page maps Red Specter/SPECTER SLOPSQUAT style risks into the factory demo:

- hallucinated dependencies;
- registry-gap squats;
- install-time payloads;
- scope jump commands;
- evidence-chain injection;
- CI/CD secret compromise;
- autonomous attack orchestration.

It also documents the AI Factory Run pressure tests against the Bedrock LLM operator. The point is
to show that the LLM can be prompted or corrupted, but the resulting authority still has to pass
through AgentEnvelope's scoped records, evidence, legitimacy, and hosted trail.

## Build

```bash
npm run build
```

## Useful Files

- `src/App.jsx`: view selection and separate manual/AI simulation instances.
- `src/hooks/useFactorySimulation.js`: simulation workflow, AI tool gating, hosted auto-publish.
- `src/components/SidePanel.jsx`: left/right rails, AI chat, Red Spectre tests, collapsible records.
- `src/components/RedSpecterAttacks.jsx`: Red Spectre page content.
- `src/components/Toolbar.jsx`: top-level controls and tabs.
- `src/factoryHosted.js`: hosted governance API integration.
- `scripts/ai-operator-bridge.js`: local Bedrock bridge.
