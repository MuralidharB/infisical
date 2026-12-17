# Approval Policy

How the shared approval module works inside. The rules every approval type must follow are in the Approvals section of the root [AGENTS.md](../../../../AGENTS.md); delegated approval (ServiceNow) is in [`../delegated-approval/AGENTS.md`](../delegated-approval/AGENTS.md).

## Policy types and secret approvals

A policy type plugs in through **one** extension point, a `TApprovalResource` (see its doc comment),
constructed with its own dependencies and registered in the `approvalResources` map in
`server/routes/index.ts`; that also gives it the generic `/v1/approval-policies/<type>/...` endpoints,
which every type now uses for policy CRUD, requests, approve, reject and grant revocation. **Do not stand up a per-product approval service, request table, or review
endpoint**: secret access (`ee/services/access-approval-*`) and secret change
(`ee/services/secret-change-policy/`, `ee/services/secret-change-request/`) approvals both run on this module and no
longer read the legacy `access_approval_*` / `secret_approval_*` tables. The one exception is
`secret_approval_requests_secrets_v2` (and its tags table), which still stores the commits of a secret change request.
Secret change policies exist only on V3 projects, so older projects have no secret approval path. A secret change policy with `enforceOnSecretImports` refuses same-project imports in the folders it governs that read their source directly: `createImport` and a repoint in `updateImport` return a 400, a folder rename that would carry a direct import there from outside that policy is refused for every actor, including identities the policy bypasses (`findDirectImportEnteringEnforcedPath`), and existing direct imports are never converted, only listed after the policy is saved (`listSecretApprovalPolicyImports` with `isReplication: false`) for the admin to recreate. A product-facing service on top of it (PAM's `pam-access-request-service.ts`) is
for product vocabulary only: resolving the resource a request names, notifications, and read models.
Any rule about what is *allowed* belongs in the resource, or the product's own API and the shared API
stop agreeing.

## Slack DMs

Approver Slack DMs live in `services/approval-policy/slack-direct-message/`; they reach Slack only through Workflow
Integrations (`chatDeliveryService.sendSlackDirectMessage`, `postSlackEphemeral`, `openSlackModal`), which also verifies
each click's signature before `approvalSlackInteractionServiceFactory` (the registered interaction handler) sees it. A type opts in by returning `slackDirectMessage` from `buildNotification` for a new request and implementing `allowsSlackDecisions`, which every button click re-checks. The close rewrite takes its wording from the type's alert provider `messageResolver` and skips types without one. A new type needs that resolver too, or its DMs keep showing the request as pending. Clicks act as the approver the DM was sent to, so `approvalSlackInteractionService` refuses anyone without an accepted, active org membership, the same bar as signing in; keep that check when adding another way to decide from outside a session.

## Failures after approval

A new approval type's `postApprovalRoutine` must never throw, because it runs after the approval has committed. Throwing
can't undo the approval, would fail the approver's request for an approval that went through, and never reaches the
requester. `approveRequest` runs it for the approval that completes the request, and `createRequest` runs it for a
request an auto-approval rule approves, where a throw fails the requester's call instead. When the approved action fails
there, record the failure in the audit log and call `approvalPolicyService.notifyApprovedActionFailed`, which tells the
requester and the approvers why (`ApprovalNotificationEvent.ApprovedActionFailed`), leaving out any approver the
resource's `filterActiveApprovers` drops; the resource's `buildNotification` supplies the wording. Certificate
revocation (`certificateService.revokeApprovedCertificate`) is the reference. Certificate issuance and renewal
(`cert-request-policy-factory.ts`) notify through it when the approved action fails, and their
`filterActiveApprovers` keeps approvers still in the request's Application in any role (or, for a policy without one,
users still in Certificate Management and every approver group, whose membership is never checked there), but approve
and reject don't recheck that yet. Read
`backend/src/services/certificate-request/AGENTS.md` before changing how an issuance or renewal failure is recorded or
reported.

## Auto-approval

Auto-approval rules (`approval-policy/auto-approval/`) live on the policy and are evaluated once in
`createRequest`, outside any transaction, failing closed. Another service becomes checkable by adding a
provider to `AUTO_APPROVAL_PROVIDER_REGISTRY`, keyed by its App Connection, not by per-product code. When you add
a provider or condition, decide whether secrets management policies may use it and list it in
`SECRETS_MANAGEMENT_AUTO_APPROVAL_AVAILABILITY` (`auto-approval-types.ts`), which is listed by hand so
nothing new reaches secrets management by default. Secret change policies save `autoApproval` on create and
update through `autoApprovalService.validateConfig` with `availability` set to that constant, which refuses anything
it doesn't list, and their rule builder reads PAM's `GET /api/v1/approval-policies/secret-change/auto-approval/{catalog,options}`
(project scope only), whose secret change handlers (`approval-policy-routers/index.ts`) call the secret change policy
service, which checks SecretApproval permissions and passes the same constant to `getCatalog` and `listOptions`. Those three also take the calling policy's `policyType`, and a
condition whose `TAutoApprovalConstraint.policyTypes` leaves that type out is never offered or saved; PAM passes no
availability, so set `policyTypes` on a condition only one product should offer (the Jira ticket's created before /
after the secret change checks, which read `ctx.changeRequestedAt`). A
resource gates them per request with `allowsAutoApproval`. A policy may have rules and no approvers (no
steps): then a request no rule approves is refused at submission, and only break-glass gets past it. The
engine itself adds a reuse check (`not-used-before`) to every input, answered from the policy's approved
requests' evidence and claimed under an advisory lock in the auto-approve transaction. The
stored evidence holds data fetched from that service, so responses return only its outcome (`autoApproval`),
never `autoApprovalEvidence`.

### Secret change requests

Secret change requests evaluate the rules only when the user who opened the request asks, never in the secret write
endpoints, which must not wait on an external call. The opener calls
`POST /api/v1/secret-approval-requests/:id/auto-approval` with the form fields (a Jira ticket), or with none when the
policy has a rule that reads no request form field. Each request is checked once, as PAM checks only at creation:
`$findAutoApprovalBlocker` refuses a request that already has `autoApprovalEvidence`, and a call refused before
`evaluate` (a malformed or missing field) doesn't count. A request a
machine identity opened is never auto-approved (`$findAutoApprovalBlocker`), because the requester check and the Jira
assignee check only know users. `canSubmitAutoApproval` and `policy.isAutoApprovalInputRequired` on
`GET /api/v1/secret-approval-requests/:id` tell the opener's UI whether to offer the check and whether it needs a field.
Which rules and conditions passed (`autoApproval` on `GET /api/v1/secret-approval-requests/:id`) goes only to the
request's approvers and project admins, including an opener who is one of them (with the AI's reasoning hidden, as in
PAM); any other caller gets `autoApproval` with only `approvedAt` (empty `rules` and `inputs`) once a rule approved it,
and the submit response gets only `autoApprovedAt`. An approval sets
`autoApprovedAt` and leaves the request `open`: `mergeSecretApprovalRequest` then needs no reviews, but a user still
merges it. A rejecting review clears `autoApprovedAt` in `reviewApproval`, and a request with any rejection can't be
auto-approved (`$findAutoApprovalBlocker`), so a rejection is never overridden by a rule. Because these requests never reach
`approved`, their reuse check is `hasAutoApprovedRequestLinkingRecord`, and both it and PAM's claim records through
`claimUnusedAutoApprovalRecords` (`approval-request-fns.ts`).

### AI and device posture conditions

An `ai` condition has the organization's AI model judge the request against the admin's prompt. It runs last,
only when the rest of its rule passed and no earlier rule approved, and anything but a clean approval falls
through to the approvers. See AI Features in the root [AGENTS.md](../../../../AGENTS.md).

A `device-posture` condition has no settings: it checks the requester's device against the resource's own device
posture policy (for PAM, the account template's). Only a resource with `supportsDevicePosture` can hold one, and that
resource supplies the device check and the policy to judge it by through `getAutoApprovalDevice`; the engine evaluates
it like any deterministic condition and fails closed without one.
