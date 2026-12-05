# OpenCase-AI

OpenCase-AI is a shared email workspace for support teams. It connects a Gmail or Microsoft Outlook mailbox, classifies incoming requests, routes conversations, and prepares replies grounded in workspace knowledge and connected business data. Operators can review the evidence, edit the reply, and approve delivery from the original mailbox.

**Deployment status.** The app runs in local Docker. A representative pilot still needs live mailbox and business-provider validation, model quality and capacity checks, and deployment-specific privacy and operational review. See the [implementation roadmap](docs/implementation-roadmap.md).

- [Start locally](#start-locally)
- [Work a conversation](#work-a-conversation)
- [Product capabilities](#product-capabilities)
- [Operate the deployment](#operate-the-deployment)
- [Reference guides](#reference-guides)

## Start locally

You need Docker with Compose and OAuth credentials for the mailbox provider you plan to connect. Configure those credentials in `.env` using the [Gmail setup guide](docs/gmail-integration.md) or [Microsoft Outlook setup guide](docs/microsoft-integration.md). Keep generated secrets and provider credentials out of version control.

On Windows, initialize `.env`, add your provider settings, then start the stack from the repository root.

```powershell
.\scripts\init-local-env.ps1
# Configure the provider in .env before starting.
.\scripts\start-stack.ps1
```

On Linux, initialize `.env` from [the example](.env.example), supply independent application secrets and provider settings, then run `bash scripts/start-stack.sh`. Pull the runtime image first if it is missing, or build it locally with the development overlay.

```bash
docker compose -f compose.yaml -f compose.dev.yaml --profile qwen up -d --build
```

Open [the workspace](http://localhost:8000) and check [API readiness](http://localhost:8000/ready). Before generating replies or indexing knowledge, wait for the Ollama model jobs to finish. Local Compose defaults to Qwen3 4B for drafting and `nomic-embed-text` for embeddings. Ridge classification runs on CPU. Keep the embedding model consistent with the indexed data, or re-index when switching models.

## Work a conversation

1. **Create or join a workspace.** Create an email-and-password platform account, verify it, and create a named workspace or accept an invitation. The same account can switch among its workspaces.
2. **Connect a mailbox.** A workspace Owner connects Gmail or Outlook from **Settings** or **Get started**. Mailbox OAuth authorizes mailbox access. Platform sign-in uses your OpenCase-AI account. Grant the provider's send permission when you are ready to test delivery.
3. **Set a subject filter and send a test email.** Sync is forward-only from connection time. The case-insensitive subject keyword gates full-body processing and classification. A blank filter pauses that processing. The inbox supports search, status filters, and message details. Mail attachment metadata is stored while attachment files stay with the provider.
4. **Review and route the intent.** Ridge assigns clear requests to one of 16 intents. Ambiguous messages go to intent review. An Owner or Admin can correct the intent before delivery starts, which reapplies routing and replaces the obsolete unsent draft.
5. **Add evidence and enable drafting.** Add a policy, FAQ, or other relevant knowledge. Set the workspace tone, signature, and evidence policy in **Settings**. Enable Qwen drafting and open the task in **Reply review**.
6. **Check and approve the reply.** Inspect sources and individual claims, edit the text, and rerun the evidence check. You can supply a confirmed fact and regenerate, or reject the draft. **Approve & send** queues the exact checked text for threaded delivery through the source mailbox.
7. **Recover when a delivery needs attention.** Approval and dispatch check for changes already synced to the thread. A stale draft returns to review and requires regeneration. When a provider leaves delivery uncertain, use **Check Sent** to reconcile the outcome before another attempt.

## Product capabilities

### Team inbox and routing

- Workspace roles include **Owner**, **Admin**, **Agent**, and read-only **Viewer**. Email-bound invitations expire after seven days. Agents and Viewers can be restricted to selected intent classes.
- Assign conversations, move them between **Support** and **Billing**, set priority and SLA due dates, add internal notes, and record resolution or handoff. Reply locks and revision checks help prevent competing edits.
- Configure ordered mailbox rules using finalized intent and optional sender, sender domain, or subject criteria. A dry run previews the winning rule, assignment, SLA, and workflow steps. Workspace intent rules provide the fallback.
- Background workflows can apply assignments, fetch tracking information, and queue drafts once per message or conversation. Workflow drafts require explicit approval. Refund and return reviews surface relevant transaction facts, policy evidence, and missing information.

### Drafting, knowledge, and quality

- Drafts can use conversation history, retrieved workspace documents, and validated business lookup results. Evidence checks associate claims and material promises with sources. The **Require workspace evidence** setting blocks generation when retrieval finds only the incoming email or conversation history.
- Owners and Admins can approve versioned acknowledgement and missing-order-number templates. Eligible messages can use a template without running the drafting model. Templates still go to Reply review for approval.
- Index notes, public HTTPS pages, and text-based PDF, TXT, or Markdown documents. PostgreSQL with pgvector stores the source hierarchy and embeddings. Sources can be shared with the workspace or kept private to their creator. Archived sources are excluded from normal retrieval. Review model-suggested knowledge before publishing it.
- Reply revisions preserve draft and approval history. **Quality review** samples routine and higher-risk drafts for human scoring. Reply and conversation analytics cover edits, sends, rejections, resolutions, and handoffs.
- The initial pilot uses manual approval. An optional per-mailbox automatic-send setting is separately documented. It applies to eligible new drafts under score, evidence, and delivery safeguards. [Reply automation](docs/reply-automation.md)

### Business integrations

Open **Integrations** to configure a public HTTPS JSON API using a base URL, a fixed lookup path, and optional bearer credentials. The app issues read-only GET lookups and can use validated results as draft evidence. Responses up to 64 KB are stored within the workspace and expire after 30 days. Saved results can be retrieved through `GET /api/v1/integration-lookups/{lookup_id}`.

Configured POST actions enter an approval queue. If an action's outcome is uncertain, an Owner or Admin can verify the final result with the provider and record the outcome and a verification reference in **Integrations**. A confirmed non-execution can create a separate retry request for fresh approval. Reconciliation is audited.

The connector supports generic HTTPS JSON contracts. The selected provider's live response and recovery behavior still need pilot validation.

### Administration, security, and billing

- Workspace isolation covers messages, knowledge, queues, integrations, and billing data. Session revocation, CSRF checks, rate limits, daily processing quotas, and redacted audit events support operational controls.
- A separately granted **Superuser** panel manages workspaces, membership, runtime model settings, suspension, and queue operations. Workspace owners can export data or delete their workspace.
- Pilot includes 100 drafts during a 30-day trial. Starter (€99), Growth (€199), and Scale (€299) include 500, 2,000, and 8,000 drafts per UTC calendar month. The workspace shares the allowance. Successful drafts and regenerations count, while edits, failed attempts, evidence rechecks, and sends leave the allowance untouched. Reply review shows usage and the reset date.
- Invoice prices are editable at issue time. Superuser records payment to apply the selected plan. Drafting pauses when the allowance runs out or the covered period ends. Inbox processing and existing replies remain available. Automated checkout and subscriptions remain roadmap items.

## Operate the deployment

The browser uses FastAPI. PostgreSQL with pgvector stores workspace data, workflow state, and knowledge. Alembic applies schema changes. The worker handles sync, classification, drafting, workflows, and send dispatch. Redis backs rate limiting, and the optional monitoring profile starts Prometheus.

| Surface | Purpose |
| --- | --- |
| `GET /health` | Liveness |
| `GET /ready` | Database connectivity |
| `GET /metrics` | Prometheus metrics on a private operational surface |
| `/docs` | Interactive local API reference |

Run the PostgreSQL-backed test suite through the Compose test profile. The test service uses the dedicated `email_agent_test` database.

```bash
docker compose --profile test run --rm --build tests
```

Preview retention cleanup with `docker compose exec -T api python -m scripts.apply_data_retention`. Add `--apply` to purge expired records. Default windows are 180 days for mail, 365 days for knowledge, and 30 days for integration lookup results. Local Compose leaves retention and backups to the operator. `docker compose down` preserves named volumes.

The [production Compose reference](compose.production.yaml) provides a TLS proxy, secret-file mounts, and separate API and worker containers. Use the [production readiness guide](docs/production-readiness.md) for managed database configuration, backup and restore, key rotation, OAuth, monitoring, and launch checks.

## Reference guides

| Guide | What it covers |
| --- | --- |
| [Gmail](docs/gmail-integration.md) and [Microsoft Outlook](docs/microsoft-integration.md) | OAuth, incremental sync, scopes, and threaded replies |
| [UI feature checklist](docs/ui-test-checklist.md) and [reply automation](docs/reply-automation.md) | Operator workflows, roles, approval, and send safeguards |
| [Hierarchical knowledge](docs/hierarchical-knowledge.md) | Document extraction, citations, indexing, and re-indexing |
| [Superuser controls](docs/superuser-testing.md) | Platform administration and runtime controls |
| [Privacy data inventory](docs/privacy-data-inventory.md), [DPIA screening](docs/dpia-screening.md), and [AI Act readiness](docs/ai-act-readiness.md) | Working governance materials for deployment-specific review |
| [AI literacy checklist](docs/ai-literacy.md), [privacy notice draft](docs/privacy-notice-draft.md), and [processor terms draft](docs/processor-terms-draft.md) | Operator training and draft customer-facing documents |
| [Classifier and reply benchmarks](docs/classifier-benchmarks.md) and [evaluation fixtures](configs/evals/README.md) | Research datasets, experiments, and model evaluation |
| [Implementation roadmap](docs/implementation-roadmap.md) | Pilot verification, production launch, and future product work |
