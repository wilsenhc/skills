---
name: lerd-restart
description: "Restart the current lerd project end to end: its site container, declared services, and enabled workers (queues, scheduler, Vite, custom), then verify they are running and report what changed. Use when the user asks to restart everything for a lerd project or runs /lerd-restart."
---

# lerd-restart

Restart the current lerd project's application, services, and workers so it is
running again and background jobs reload their environment. Work from the
project root (the folder holding `.lerd.yaml`).

Use the lerd MCP tools (`site`, `service`, `worker`, `diag`) and the `lerd` CLI
for reads the MCP does not expose (`lerd sites`, `lerd service list`). If the
lerd MCP tools are unavailable, use the matching `lerd` CLI command instead
(shown in parentheses). Do not operate on other sites or services.

## Workflow

1. **Check the project.** If `.lerd.yaml` is absent from the current folder, say
   no `.lerd.yaml` was found and stop — nothing changed.

2. **Check lerd is up.** Call `diag` `{action: "status"}` (`lerd status`). If DNS,
   nginx, or the watcher is not ok, tell the user lerd is down and to run
   `lerd start`, then stop — nothing changed. Never run `lerd start`, `lerd
   stop`, or `lerd quit` yourself.

3. **Resolve the site.** Call `site` `{action: "list"}` and match the entry whose
   `path` is the current folder's real path (for a git worktree, match the main
   checkout's path). Run `lerd sites` and read the row for that site.
   - Not registered: tell the user to run `lerd link`, then stop — nothing changed.
   - `paused`: call `site` `{action: "unpause", site}` (`lerd unpause <site>`)
     and note it in the report.
   - Record the previous status (`running`, `stopped`, or `paused`) for the report.

4. **Restart the application.** Call `site` `{action: "restart", site}`
   (`lerd restart <site>`). This restarts the container or dev server serving
   the site (PHP-FPM, FrankenPHP, custom container, or host proxy).

5. **Restart the project's services.** Read `services` from `.lerd.yaml`; if
   `.lerd.local.yaml` sets `services`, use that list instead (a local list
   replaces the committed one). Inline definitions contribute their `name`.
   For each service:
   - Call `service` `{action: "restart", name}` (`lerd service restart <name>`).
   - If restart fails, call `service` `{action: "start", name}`
     (`lerd service start <name>`).
   - If lerd discloses an image download for a missing service, do not pass
     `confirm: true`; report the image and size and leave it for the user.
   - A service lerd does not manage (an external database, for example) has no
     container to restart; report it as skipped.

6. **Restart the project's workers.** Call `worker` `{action: "list", site}`
   (`lerd worker list`, plus worker state from `lerd status`) to learn each
   defined worker's `running` and `orphaned` flags.
   Target set = the effective `workers` list (the `workers:` list in
   `.lerd.yaml`; if `.lerd.local.yaml` sets `workers`, use it instead), with
   `.lerd.local.yaml` `worker_overrides` applied (`true` adds, `false` removes),
   plus any defined worker marked `running: true`. Ignore and report names
   marked `orphaned`.
   For each target worker:
   - If it is running, call `worker` `{action: "stop", site, worker}` then
     `worker` `{action: "start", site, worker}` (`lerd worker stop <name>` /
     `lerd worker start <name>` from the project root).
   - Otherwise call `worker` `{action: "start", site, worker}`.
   - Omit `options` so the project's saved `worker_options` stay in effect.
   - This restarts queues, the scheduler/cron, Horizon, Reverb, Vite, Stripe
     listeners, and custom workers alike.

7. **Heal and verify.** Ensure everything is running; do one retry per failed
   item, never loop:
   - Check `worker` `{action: "health", site}`. For each unhealthy unit, call
     `worker` `{action: "heal", site, unit}` (`lerd worker heal <worker>` from
     the project root), then call `worker` `{action: "start", site, worker}`
     again so its enabled state matches the project config.
   - Run `lerd sites`: the site must read `running`.
   - Run `lerd service list`: every managed project service must read `active`.
     If one is `sleeping`, `stopped`, or missing, call `service`
     `{action: "start", name}` once more and recheck.
   - Call `worker` `{action: "list", site}` and `worker` `{action: "health", site}`:
     every target worker must be `running` with no unhealthy units.
   - Call `diag` `{action: "status"}` (`lerd status`) once more to confirm core
     health. Do not report success for anything still down.

8. **Report.** Print what was done and changed, in this shape:

   ```markdown
   ## lerd restart — <site>

   - Site: restarted (was running | was stopped | was paused → unpaused)
   - Services: `redis` restarted, `postgres` restarted, `mailpit` started (was stopped)
   - Workers: `queue`, `schedule`, `reverb`, `ai`, `vite` restarted
   - Verification: site running · 4/4 services active · 5/5 workers running
   - Warnings/Failed: <remaining failures, skipped orphans, downloads needing confirmation>
   ```

   List only sections that apply; say "none" for empty ones. On any early stop,
   report why and state that nothing was changed.
