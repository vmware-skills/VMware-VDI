<!-- weekly-highlights:2026-12-07:start -->
## This week — 7–13 December 2026

Based on main and published releases at the time of this update.

- No new runtime changes or GitHub release during 7–13 December. Existing VDI operations are unchanged.
- No additional Horizon/backend acceptance is claimed by this weekly documentation update.

### 中文

- 12 月 7–13 日没有新的运行时代码变更或 GitHub Release，既有 VDI 运维行为不变。
- 本周文档更新不代表新增 Horizon 或其他后端验收。
<!-- weekly-highlights:2026-12-07:end -->

## v2.4.6 (2026-11-19) — Compatible MCP result contracts

Keep existing truncated/hint values and add next_offset. Requires vmware-policy>=1.26.0. Tool names, arguments, defaults and confirmation checks are unchanged.

中文：保留旧 truncated/hint，只新增 next_offset。 依赖 vmware-policy>=1.26.0。工具名、参数、默认值和确认机制不变。

## v2.4.5 (2026-11-11) — Refuse writes after incomplete Horizon inventory reads

Malformed collection envelopes and exhausted pagination budgets refuse before a complete inventory can be asserted. Confirm and occupancy acknowledgement cannot override this missing evidence. Existing measured-empty and non-paginating response compatibility remain intact. No Horizon appliance validation is claimed.

Validation: focused before-fix reproductions and repository regression suites; synthetic API contracts do not establish a positive 9.1/PAIS/Horizon appliance result.

## v2.4.3 — Security documentation and Gemini extension packaging

Released 2026-11-09.

Clarify actual capability, credential, local-write and transport boundaries where applicable.
Pin documented setup/fallback tools and make credential examples owner-only before writing,
without overwriting existing files. Runtime permissions, TLS defaults and approval behavior are unchanged.
These edits do not establish a new ClawHub scan verdict.

Add the root Gemini CLI extension manifest and discovery metadata, using the existing canonical skill and exact MCP package version. No duplicate skill entrypoint is introduced.

Runtime infrastructure operations, permissions, TLS defaults and confirmation behavior are unchanged. No new vSphere/VCF 9.x or live product compatibility is claimed. ClawHub skill and bundle verdicts are checked separately after publication; documentation corrections are not a clean-scan claim.

## v2.4.4 (2026-11-10) — Do not duplicate writes after lost responses

Restrict automatic transient retries to GET reads. A POST/PUT/PATCH/DELETE is not replayed after a transport failure or 502/503/504, even with an explicit retry budget. Teaching errors request target inspection because the mutation may already have happened; bounded authentication recovery remains separate.

Validation: existing suites, complete CLI/MCP surface comparison, structural guard checks and security scanning; exact results are retained in the private release record. Live 9.1/Supervisor, PAIS, NSX and Horizon validation is not established by synthetic tests.

中文：本轮修复和重构范围见上述说明；保留既有 Policy、审计及确认门。合成测试不代表 9.1/Supervisor、PAIS、NSX 或 Horizon 正向真机验证。

## v2.4.2 — entitlement response compatibility and proxy bypass (2026-11-08)

* Update public author/project contact metadata to `zhouwei008@gmail.com`.

### entitlement response compatibility
* The Horizon REST client now honors system proxy bypass rules for the configured origin while preserving TLS verification and CA environment settings.

* `list_entitlements` now reads the documented `{id, ad_user_or_group_ids}` response instead of returning an empty list. SID-only results retain unknown names/types, paginated principal results remain supported, and malformed entitlement data reports an error. Write previews share the same decoder and continue refusing unreadable entitlement state.


## v2.4.1 — a target-limited role can use this skill

* **Roles (HLD §18): the target resolver raised on every call.** It read a `name` field that this skill's target
  config does not have, so every call by a token whose role lists targets was refused as "cannot be resolved".
  Tokens with the built-in `admin` / `reader` roles, stdio and the CLI were not affected. Found on Log-Insight
  (same code in five skills); the new test calls the resolver on a real loaded config.

* Requires `mcp` ≥ 1.30, a security floor (GHSA-84m7-p3x7-pcfv).

## v2.4.0 — roles for network callers (HLD §18)

* Declares the role metadata vmware-policy ≥ 1.24.0 needs to apply **roles** to this server over HTTPS
  (HLD §18): how a missing target resolves. With an older vmware-policy nothing changes. Once an operator runs
  `vmware-audit roles enable`, a token's role decides which tools and targets it may use here; a refused call is
  audited as `denied`. See vmware-policy's README, "Roles for network callers".
* A target-limited role is checked against the same config the connection uses: the copy the server's connection manager loaded on its first connection. Edit `config.yaml` and restart for both to see the change.
* README and setup guide: one endpoint for several people or roles.

## v2.3.0 — calls on one target run side by side over HTTPS

When `vmware-vdi mcp` serves the network (`--transport https` or `http`), calls no longer queue behind each other.
Calls that name the same target, or name no target, now run side by side instead of one at a time (HLD §16
D-13(2), via vmware-policy 1.22.0):

- Each call gets its own session to the Horizon Connection Server for as long as it runs, so two calls never share a login.
- Each target keeps up to `VMWARE_MCP_POOL_SIZE` sessions (default 2). Each session is a login on the target, so
  raise it only as far as the account's session limit allows.
- A call that finds every session busy waits at most 300 s for one, then fails with a message saying so.
- An expired access token is still renewed in place (refresh, then a fresh login), as before.

stdio and the CLI are unchanged: one session per target, reused.

## v2.2.0 — serve MCP over HTTPS

`vmware-vdi mcp` can now serve the network as well as stdio (HLD §16, via vmware-policy 1.21.0):

```bash
vmware-audit token create alice          # once per caller; shown once
vmware-vdi mcp --transport https --host 0.0.0.0 --port 8443 \
    --cert server.pem --key server-key.pem --public-name mcp.example.com
```

Connect a client and manage callers (Claude Code shown; any MCP client with streamable HTTP and custom headers works):

```bash
claude mcp add --transport http vmware-vdi https://mcp.example.com:8443/mcp \
    --header "Authorization: Bearer $VMWARE_MCP_TOKEN"
vmware-audit token list                  # names only
vmware-audit token revoke alice          # refused from its next request, no restart
```

* Every request needs `Authorization: Bearer <token>`; the server will not start without a token, refuses Host or
  Origin values outside `--public-name`, and checks itself (unauthenticated requests must get 401) before it
  binds. `--transport http` binds loopback only, for a TLS-terminating reverse proxy.
* Audit rows record the caller as `token:<name>` and the surface as `mcp-https`. Calls naming different targets
  run in parallel; calls naming no target run one at a time.
* stdio remains the default; the `vmware-vdi-mcp` console script and `python -m` are unchanged.
* Everyone who can reach the endpoint acts with this server's account; run one endpoint per privilege level.
* Requires `vmware-policy>=1.21.0` and `mcp>=1.28`.

## v2.1.0 — offer only read tools, plus chosen write tools

`vmware-vdi mcp` can now offer a subset of this server's tools (HLD §17 D-16, via vmware-policy 1.20.0):

```bash
vmware-vdi mcp --expose read --allow-write add_entitlement
```

* `--expose read` (or `VMWARE_VDI_MCP_EXPOSE=read`) keeps only tools annotated `readOnlyHint: true`; `--allow-write a,b`
  (or `VMWARE_VDI_MCP_ALLOW_WRITE`) keeps chosen write tools on top. The default is unchanged: every tool.
* A bad value, or a name that is not a write tool of this server, stops the server before it serves (exit 2).
  Flags and environment variables are not mixed; a blank flag counts as not given. Pre-2.0 names are accepted.
* This limits what clients are offered; it is not authorization. See "Limiting which tools are offered" in
  `references/setup-guide.md`, which also notes that an agent with a shell can bypass MCP, so the account itself
  must be least-privilege.
* Requires `vmware-policy>=1.20.0`.

## v2.0.0 — MCP tools renamed verb-first

Every MCP tool in the family now follows one convention: the verb comes first (`list_…`, `get_…`, `set_…`),
and a domain word is added wherever two skills would otherwise expose the same name. In this skill pools
become **desktop pools** (vmware-avi has load-balancer pools), and sessions, machines, tasks, events, images
and the health summary gain **`vdi`** (other skills have sessions, tasks and events). All 27 tools are renamed;
none is added or removed, and parameters, annotations and behaviour are unchanged — `push_desktop_pool_image`
keeps the same confirm gate as `pool_push_image`.

| Old name | New name |
|---|---|
| `ad_user_search` | `search_ad_users` |
| `app_pool_list` | `list_app_pools` |
| `entitlement_add` | `add_entitlement` |
| `entitlement_list` | `list_entitlements` |
| `entitlement_remove` | `remove_entitlement` |
| `event_list` | `list_vdi_events` |
| `farm_list` | `list_farms` |
| `health_summary` | `get_vdi_health_summary` |
| `image_list` | `list_vdi_images` |
| `machine_get` | `get_vdi_machine` |
| `machine_list` | `list_vdi_machines` |
| `machine_maintenance` | `set_vdi_machine_maintenance` |
| `machine_remove` | `remove_vdi_machine` |
| `machine_reset` | `reset_vdi_machine` |
| `pool_get` | `get_desktop_pool` |
| `pool_list` | `list_desktop_pools` |
| `pool_push_image` | `push_desktop_pool_image` |
| `pool_set_enabled` | `set_desktop_pool_enabled` |
| `pool_utilization` | `get_desktop_pool_utilization` |
| `session_disconnect` | `disconnect_vdi_session` |
| `session_get` | `get_vdi_session` |
| `session_list` | `list_vdi_sessions` |
| `session_logoff` | `logoff_vdi_session` |
| `session_send_message` | `send_vdi_session_message` |
| `session_stats` | `get_vdi_session_stats` |
| `task_cancel` | `cancel_vdi_task` |
| `task_status` | `get_vdi_task_status` |

**CLI commands are unchanged.** The CLI's audit rows now record the new MCP tool names.

**Deny rules** in `~/.vmware/rules.yaml` written with old names keep working with vmware-policy ≥ 1.18.0 (it
matches both names); `vmware-audit policy` lists any rule that now matches more.

## v1.3.0 — the MCP instructions name the configured targets

`initialize` hands the client this server's `instructions`, and for a skill whose every tool takes a target that
text is the only place the client learns which targets exist. Until now this one shipped no instructions at all. The model then
called tools with no target, got whatever the default was, and answered confidently about the wrong system —
measured in vmware-monitor on 2026-09-15, where a standalone ESXi host was the default, so "how many VMs does the
vCenter have" was answered from that host.

The instructions now carry, built from the loaded config on every server start:

* **`Configured targets:`** — each configured target with its host, and which one answers when none is named.
* **`Choosing a target:`** — how to pick one from what the user asked, and to ask rather than guess when the
  request does not say and the targets would answer differently.

**A config that cannot be read is said out loud, not dropped.** On a machine that has not run `init` yet — every
new install — this server now reports `Configured targets: could not be read (FileNotFoundError) — run `vmware-vdi doctor`.` instead of falling silent. A client shown no listing cannot
tell "this skill has no targets worth naming" from "this skill could not read them", and only the first reading
produces a confident answer about a system nobody chose. Only the error's type is included; its text quotes the
config path.

No tool, parameter or result shape changed. A new family gate (`mcp_instructions_name_targets.py`, in
`family_smoke`) probes every server under an empty HOME, so the check runs in the state a new user is in rather
than the one the developer happens to be in.

## v1.2.0 — every gated write states its blast radius and refuses to act blind

**Behaviour changes for callers (breaking first):**

* `confirm=True` is now **refused** when something the blast radius depends on could not be read:
  a machine's `state` (`machine_reset`, `machine_maintenance`, `machine_remove`), a session's user
  (`session_logoff`, `session_disconnect`), a task's type or state (`task_cancel`), a pool's current
  `enabled` flag (`pool_set_enabled`), or the pool's current entitlements (`entitlement_add`,
  `entitlement_remove`). Before, the unread value dropped out of the preview and the call went ahead.
  The refusal is a teaching error (`{"error": ...}` on MCP, audited as a failure) naming what to check.
  The CLI calls the same ops functions, so its confirmed call refuses in the same cases.
* `pool_push_image` also refuses `confirm=True` when a machine row names no desktop pool: it could be
  in this pool, so `affected_desktops` is a lower bound. `blast_radius` gains `unattributed_desktops`,
  `unattributed_desktop_ids` and `desktops_note`, the preview says "at least N desktop(s)", and
  `acknowledge_unknown_occupancy` does **not** override this (it covers occupancy only). Before, those
  rows were dropped and the preview could say it recreates 0 desktops.
* `task_cancel` now reads the task before cancelling, so a wrong task id is a teaching 404 on the
  preview instead of on the cancel POST.
* `entitlement_add` / `entitlement_remove` now read the pool (`GET desktop-pools/{id}`) and its current
  entitlements before acting, so a wrong pool id is refused before anything is sent.

**Additive:**

* Every preview **and** every acting response of the ten gated tools carries a top-level
  `blast_radius` dict: identity, counts, identifiers up to 20, `blockers` and `unmeasured`.
  `pool_push_image`'s dict keeps its shape and semantics (`affected_desktops`, `in_session_count`,
  `in_session_users`, `occupancy`, `acknowledge_unknown_occupancy`) and gains `pool_id`, `pool_name`,
  `desktop_ids`, `blockers` and `unmeasured` (`["occupancy"]` when occupancy is unknown).
  `entitlement_add` reports `already_entitled` / `newly_entitled`; `entitlement_remove` reports
  `losing_access` / `not_entitled`. When the entitlement read answers with a list rather than an
  `EntitlementInfo` object, every page is read (`page`/`size`), so a principal on page 2 is not reported
  as "not entitled".
* The machine tools' `blast_radius` gains `assignment_unread` / `assignment_unread_count` (and an
  `assignment_note`): machines whose row has neither `user` nor `assigned_user`. Their assignment was
  not read — it is not "nobody assigned". Reported, not refused (`state` stays the gated field).
* The old per-tool keys (`would_affect`, `would_set`, `would_cancel`, `would_entitle`,
  `would_unentitle`, and `affected` on acting responses) are still returned. **Deprecated: removed in
  the next minor release** — read `blast_radius`.
* Wording (HLD §7): each `confirm` parameter now reads "False (default) returns the blast radius and
  changes nothing. True <verb>." and each description tells the model not to set `confirm=True` on its
  own because the user asked earlier. Preview hints no longer say "Re-run with confirm=True to …"; they
  say to show `blast_radius` to the user and re-run with `confirm=True` only after they agree.
* Requires `vmware-policy>=1.17.0`, which audits a `confirm=False` preview as `dry_run` and redacts long
  audit text in linear time.

## v1.1.1 — CLI reads are audited

No CLI read wrote `~/.vmware/audit.db` — only MCP calls and CLI writes (`@guarded`) did. A live
`vmware-aria resource list` left the audit row count unchanged while the same read over MCP added a row.

Every CLI command that reaches Horizon now passes the same `guard()` as its MCP twin and writes one
audit row under that tool's name (15 commands, `@audited`). Commands that reach nothing remote say so, with a reason (1, `@cli_local`).
A family gate now fails any CLI command that declares none of `@guarded` / `@audited` / `@cli_local`.

**Behaviour change:** a deny rule in `~/.vmware/rules.yaml` whose `operations` name a read tool now stops
that CLI command too, as it already stopped the MCP call.

Requires `vmware-policy>=1.15.0`.

## v1.1.0 — CLI writes answer to the same rules as the MCP tools

A write refused by a policy rule ended in a traceback; it now prints which rule refused it and
exits 1.

**CLI writes are authorised and audited under their MCP tool names.** All eleven write commands were `@guarded` under their Python function names
(`session_logoff_cmd`, `pool_push_image_cmd`, …), so a policy rule naming the
MCP tool — `operations: ["session_logoff"]` — refused the agent and let the
identical logoff through the CLI, and the shared audit database recorded the two
surfaces under two names. Each command now passes its MCP tool's name to
`@guarded`, at the same risk level, so one deny rule scopes both:

| CLI command | policy operation / audit name (was `<function>_cmd`) | risk |
|---|---|---|
| `session logoff` | `session_logoff` | high |
| `session disconnect` | `session_disconnect` | medium |
| `session message` | `session_send_message` | low |
| `machine reset` | `machine_reset` | high |
| `machine maintenance` | `machine_maintenance` | medium |
| `machine remove` | `machine_remove` | high |
| `pool set-enabled` | `pool_set_enabled` | medium |
| `pool push-image` | `pool_push_image` | high |
| `entitlement add` | `entitlement_add` | medium |
| `entitlement remove` | `entitlement_remove` | medium |
| `task cancel` | `task_cancel` | medium |

Audit rows for these commands carry the new names from this release on; rows
written earlier carry the `_cmd` names. A rule written against an old CLI name
should be changed to the MCP tool name. Note `session message` maps to
`session_send_message`, not `session_message`.

New regression test `tests/eval/regression/test_cli_writes_guarded.py`: every
CLI command that calls a `[WRITE]` ops function must be `@guarded`, under the
name and risk level of the MCP write tool that calls the same ops function
(derived by AST — commands registered by decorator or by `app.command(...)(fn)`
— with a floor so a scan that matches nothing fails), plus an end-to-end check
that a deny rule naming `session_logoff` stops the CLI command before it
connects.

**Environment-scoped deny rules now apply to CLI writes.** The skill's environment resolver was
registered only when the MCP server was imported, which the CLI never does — so a
`freeze-production-writes` rule stopped the MCP tool and not the CLI command doing the same
thing. It now lives in `policy_environment.py`, imported by both surfaces. (With vmware-policy
1.13.1 the CLI's `--config` file is the one whose labels are judged.)

**OpenClaw could not show this skill to the model.** `metadata.openclaw.requires` listed
config *file paths* under `requires.config`, which OpenClaw reads as `openclaw.json` keys that
must be truthy — so the skill was "needs setup / not visible to the model" whatever was on disk
(verified on OpenClaw 2026.6.35). `requires.env` named an optional override and `requires.bins`
demanded a CLI that a plugin install (uvx) never has. `requires` is now `anyBins: [<cli>, "uvx"]`;
the variables are still declared, under `optional.env`.

**Install commands in the skill pin this release.** ClawHub reviews SKILL.md and references/,
not the package they install, so an unpinned `uv tool install` vouched for code nobody reviewed.
Every install command for this package in the skill now names this version.

**A config path written as `~/…` now resolves.** Every MCP example config and setup-guide snippet
sets `VMWARE_VDI_CONFIG` to `~/.vmware-vdi/config.yaml`, but MCP clients pass env values verbatim and the
path was used unexpanded, so copying the snippet gave "Config file not found" for a file that was
there. `~` is now expanded in the variable and in `--config`.

## v1.0.7 — one answer per .env, on every platform

`.env` permissions are decided by `vmware_policy.fsperms` instead of POSIX mode
bits. On Windows a single command printed both a red "has permissions 0o666
(should be 600). Run: chmod 600" from this hot path — where `chmod` does nothing
— and a green "this platform does not express file permissions as POSIX mode
bits ... run: icacls" from `doctor`, about the same file in the same run. `doctor`
had been moved to the three-state check and the path that runs on *every* command
had not. An unmeasurable platform is now silent here rather than loudly wrong.

## v1.0.6 — the test suite runs on a non-UTF-8 machine, and the guardrail tests with it


**The suite now runs on a cp936 machine.** Round 3 of the VCF 9 field testing ran
on Windows Server 2025 with locale cp936. Across the family four repos' suites --
1687 tests -- never executed at all, dying at collection reading our own UTF-8
sources, and 101 more failed the same way. Most of those were the tests that
verify the destructive-operation guardrails: the guardrails were fine, the tests
that check them could not open a file. On the UTF-8 CI every one of them was
green. A security test that cannot run is not a security test.

Every text read and write here names its encoding now, `tests/` included -- the
previous round fixed only the package, which is why this came back. A gate in
`family_smoke` scans both trees by AST, and the whole family's suites were re-run
under an ASCII locale to confirm: 15 of 15 green, from 1 of 15.

**`--help` no longer dies on a console that cannot encode it.** On any console
whose encoding cannot carry the characters in our own help text, `--help` exited
with a `UnicodeEncodeError` traceback -- unavailable exactly on the machines
where it is most needed. Four repos were affected; the handler is now relaxed in
all fifteen so a glyph degrades instead of killing the command.

**Its environment resolver no longer answers for other skills.**
`set_environment_resolver` wrote one process-global slot and twelve servers
registered into it at import time, so the last one won for all of them --
measured taking a `freeze-production-writes` rule from DENY to ALLOW on another
skill's production target. Registration is keyed by skill now (requires
vmware-policy 1.12.0).

**Unknown tool arguments are refused instead of dropped.** The schema declared
`additionalProperties: false` and the runtime accepted them anyway, so a filter
argument whose name a model guessed wrong returned the *unfiltered* result with
nothing to indicate anything had been discarded. Fixed in vmware-policy 1.12.0
and in force here.

Requires vmware-policy 1.12.0.

## v1.0.5 — the guard on the most destructive call was reading a field that does not exist

The guard on the family's most destructive operation was measuring nothing.
`pool_push_image` counts users in session before pushing an image to every
desktop in a pool, and it read `user_name` — a field the Horizon API does not
have. The real one is `user_id`. Every pool looked unoccupied, and all five
existing tests mocked the non-existent field.

Occupancy that cannot be determined is no longer reported as zero: it is
`unknown`, and an unknown occupancy refuses `confirm=True` rather than pushing
through it, with an explicit override that lands in the audit row.

Eight write tools also still turned a login 404 into "Pool not found, run
pool_list" — the circular advice the previous release removed from the read
path, alive on the write path.

**The `vmware-policy` floor moves to >=1.11.0.** Policy 1.11.0 stops the engine
failing open: on a host whose locale is not UTF-8, reading `rules.yaml` raised a
decode error that was swallowed, and a `freeze-production-writes` rule came back
ALLOW. No new API is used here, so the floor could have stayed — it is raised
because leaving it low means a user resolving 1.10.0 keeps the permissive engine
and the fix never reaches them. One behaviour travels with it: on a host whose
rules file cannot be read, operations move from all-allowed to all-denied.
`VMWARE_POLICY_DISABLED=1` is checked above the rules, so the escape hatch does
not itself depend on them loading.

Also in this release: the suite no longer appends to the operator's real
`~/.vmware/audit.db`. It held over 30,000 rows dominated by tool names nobody
had invoked, including 1,400 entries for a destructive operation that never
happened — an audit trail carrying test fiction cannot answer the question it is
kept for.

## v1.0.4 — the schema an agent reads now carries the descriptions

Parameter descriptions reach the JSON schema for the first time. An MCP client
sees the schema, not the docstring, and this repo's coverage of `description`
and `additionalProperties` was 0% — while nearly every parameter was already
described in an `Args:` block no client ever receives.

Measured on a real VCF 9.1 estate, the gap produced a silent failure with no
error at any stage: a parameter name guessed wrong is discarded and the tool
returns the full unfiltered result; a value guessed wrong (`power_state=
"running"`) returns 0 rows where there were 11.

vmware-policy 1.10.0's `describe_tool_parameters` copies what is already
written, so the docstring is now load-bearing and the two cannot drift apart. It
removes the `Args:` block from the description once copied — both travel in
every `tools/list` response, so leaving it bills the same sentences twice
against the manifest's token budget. `additionalProperties` is closed: an open
schema is room for a model to invent arguments that are then silently
discarded, which is the other half of the same failure.

**The `vmware-policy` floor moves to >=1.10.0.** Older releases have no
`describe_tool_parameters`, and resolving one gives an ImportError at server
start rather than a missing feature.


## v1.0.3 — two messages that sent you in a circle

Found against a real VCF 9.1 estate.

**A 404 on login was diagnosed as a bad object id.** The remedy printed was
"list the parent collection first (e.g. the pool_list / session_list /
machine_list tools) and copy an exact id". A login has no id, and `pool_list`
logs in first — it is the call that just failed. Following the advice
reproduced the error, one API call per lap. On `POST /rest/login` a 404 means
nothing answers at that path: wrong host or port, or a Connection Server that
predates the REST API entirely (it is Horizon 8; Horizon 7 has no `/rest`),
which is the most common real cause and is now what the message says. 405 gets
the same treatment, since a proxy that forwards the path but not the method
answers that.

**`doctor` reported "Config file missing" while reading the real config.** With
`VMWARE_VDI_CONFIG` naming a perfectly good file, the config check looked at the
default path, announced it was missing, and told the user to copy
`config.example.yaml` to `~/.vmware-vdi/` — in the same report that went on to
list the real file's three targets. Following that advice creates a second
config which is then ignored. The precedence now lives in one
`resolve_config_path` that every check uses.

Also: `server.json` never started the MCP server — it carried only the package
identifier, so a registry client composed `uvx vmware-vdi`, which runs the CLI
and exits.

Still beta in substance: the REST endpoints are verified against the official
Horizon Server API, but GET response field names and a few write bodies remain
defensive, pending a real Connection Server.

## v1.0.2 — two wrong numbers: the server's own version, and the advertised tool count

Both defects were invisible to the test suites and both were user-facing.

- **The MCP server reported the SDK's version as its own.** `FastMCP` accepts no
  `version` argument and leaves the lowlevel server's at `None`; with it `None`
  the SDK answers `initialize` with its OWN version. Every skill in the family
  therefore told its client it was mcp 1.29.1 — a number that exists for no
  package here, and one that would change with an SDK bump and no code change of
  ours. Verified end to end rather than by reading: unset the field and a probe
  server reports the installed SDK's version; set it and it reports ours.

Also new: this repo is installable as a Claude Code plugin
(`/plugin install vmware-vdi@vmware-skills`). The skill and its MCP server arrive in
one step; nothing is duplicated, the manifest points at the existing `skills/`
tree. family_smoke gained three gates — the server's reported version, the plugin
manifest's agreement with pyproject, and the advertised tool count against the
live registration.

## v1.0.1 — moved to vmware-skills org + MCP Registry namespace io.github.vmware-skills/vmware-vdi

Repo transferred from github.com/zw008 to github.com/vmware-skills (redirects preserve old links).
MCP Registry server renamed to `io.github.vmware-skills/*`; the old `io.github.zw008/*` entry is deprecated.
All in-repo links updated. No functional code change on this line beyond the org move.

## v1.0.0 (beta) — first release

The family's 14th skill: **vmware-vdi** — VMware/Omnissa Horizon VDI intelligent operations through the
Horizon 8 Connection Server REST API. Independent version line (not aligned to the family's 1.8.x).

**27 MCP tools (16 read / 11 write)** + full CLI parity, across monitoring / statistics / management /
ops-actions / tasks:
- **Sessions** — list/get, logoff, disconnect, send-message (help-desk core).
- **Machines** — list/get, reset, enter/exit maintenance, remove.
- **Pools** — list/get, enable/disable, **push-image** (recreates every desktop; highest blast radius in
  the family — preview states affected-desktop + in-session-user counts).
- **Monitoring & statistics** — one-glance health, session stats, pool utilization, audit events.
- **Catalog & access** — farms, application pools, instant-clone images, AD search, entitlement
  list/add/remove.
- **Tasks** — pool-scoped task status + cancel (image push / provisioning).

**Governance (family harness)**: every write goes through `@vmware_tool`/`@guarded` → `~/.vmware/audit.db`;
destructive CLI writes double-confirm + `--dry-run`; Connection-Server text is `sanitize()`d; authorization
is delegated to the Horizon admin role (a read-only role refuses writes at the server, un-bypassably).

**Friendly onboarding**: `vmware-vdi init` connects to a Connection Server and discovers your pools,
machines, and sessions with next-step hints.

**Supported**: Horizon 8.x (primary) and the latest Omnissa Horizon (2406/2412+); same `/rest/v1` API.

### Beta caveat (please read)
REST **endpoints** are verified against the official Horizon Server API operation index. GET-response
**field names** and a few write bodies are defensive (`.get()` with fallbacks) and **pending validation
against a live Connection Server** — on a field-name mismatch a list reads empty rather than crashing.
First production use should run `vmware-vdi init` on a real Horizon 8 and confirm the session/machine/pool
projections and the apply-image / entitlement bodies; please file an issue with raw `*_get` output if a
projection looks empty. Quality: 32 regression tests, ruff clean, bandit 0 issues, tool endpoints pinned
to a verified spec set.
