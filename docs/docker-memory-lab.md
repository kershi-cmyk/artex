# Docker worker memory lab (issue #2413)

Run these checks only on a disposable Linux test machine with its own Docker
daemon and a clean checkout. `artex-runner` discovers managed containers by
global labels during `Recover` and removes old egress proxies. Do not reuse a
production or shared daemon.

Use one local Unix socket throughout the run. Set `ARTEX_DOCKER_SOCK` to
its absolute path or set `DOCKER_HOST` to the matching `unix://` URL.
The helper rejects conflicting values, remote endpoints and an explicit
non-default Docker context. Without either socket setting it requires
the default context and uses `/var/run/docker.sock`.

Run `scripts/docker-memory-lab.sh` from the checkout root. It supports
`prepare`, `start <MiB>` (512 to 32768), `status <task>`, `cleanup <task>...` and `recover <task>...`.
Run `bash scripts/test-docker-memory-lab.sh` to check the helper with a mock Docker CLI.
Require `ARTEX_MEMORY_LAB_CONFIRM_DISPOSABLE=1` and an empty managed-container inventory
on the disposable daemon. `prepare` writes lab-only credentials to
`.env.docker-memory-lab` (mode 0600). Explicitly exported credentials take precedence over the file. `cleanup` accepts multiple task IDs, verifies
worker/proxy removal for every ID, stops the runner and checks the inventory
again before `down`. Stop issuing requests before cleanup.
If the final check reports a late worker or task network, keep the runner stopped and
all request sources disabled. Verify the surviving task IDs on the same
disposable daemon. Run `scripts/docker-memory-lab.sh recover lab4 labheavy`
with only the verified IDs. Recovery requires an exited lab runner and
refuses unrelated managed containers. It force-removes the verified
containers by ID, checks the inventory again, removes their managed task
networks and tears down the lab without reopening admission.
Only `recover` can tear down the stopped lab without credentials. It ignores
the credential file, so recovery works even if the file is lost or damaged.
It supplies placeholders for Compose interpolation and never starts
services or contacts the runner API.

Sample `status` before and during the run and once after it. Compare
`oom_kill` in `memory.events` against the baseline. A worker can survive a
killed command. A stopped worker reports its Docker OOM flag and exit code
and returns a nonzero status. Exit 137 alone does not prove an OOM.
If the worker changes while sampling, discard that sample and run `status`
again. Compare counters only within the same container and start time.
Use fresh worker IDs for peak comparisons because `memory.peak` spans the
worker lifetime. Where unavailable, report the highest sampled
`memory.current` and the sampling interval.

1. Run `prepare` to build the runner, worker and proxy images.
2. Run `start 4096` and send an authenticated `POST /v1/tasks/lab4/exec` with
   `{"argv":["/bin/true"],"timeout_ms":10000}`. Expect `Memory=4294967296` for
   `artex-worker-lab4`. The runner listens on an internal network. With the
   default lab credentials file, run the request inside its container.

   ```sh
   docker compose --env-file .env.docker-memory-lab -f docker-compose.yml -p memlab \
     exec -T artex-runner sh -c 'curl -fsS -H "Authorization: Bearer $ARTEX_RUNNER_TOKEN" \
     -H "Content-Type: application/json" --data-binary @- http://127.0.0.1:8789/v1/tasks/lab4/exec' <<'JSON'
   {"argv":["/bin/true"],"timeout_ms":10000}
   JSON
   ```

   Use the same Docker endpoint for this command. If you set only
   `ARTEX_DOCKER_SOCK`, first export `DOCKER_HOST="unix://$ARTEX_DOCKER_SOCK"`.
   Run `cleanup lab4` before starting the next comparison.
3. Repeat with `start 6144` and `start 8192`, using a fresh task ID and running
   `cleanup` for all IDs between runs. Expect 6442450944 and 8589934592 bytes.
   Each start requires an empty managed inventory. Restarting alone keeps
   existing worker limits.
4. Mixed runs require the Docker runner and Compose settings from #2434.
   The lab calls the runner directly, so it does not require panel scheduling.
   Export `ARTEX_WORKER_HEAVY_MEMORY_MIB=6144` or `8192`
   and run `start 4096`. Use `/exec` for standard tasks. Send
   `{"argv":["/bin/true"],"timeout_ms":10000,"worker_memory_profile":"heavy"}`
   to `POST /v1/tasks/labheavy/exec-heavy` for a heavy task. Warm the workers
   and run the same fixed payload three times for each combination of one
   standard, one heavy, standard plus heavy and two heavy tasks. Record exit
   code, duration, output integrity, cgroup peaks and OOM events, available
   memory, PSI, vmstat and swap. Keep task parallelism constant.
5. If 4 GiB reproduces OOM deterministically and 6/8 GiB succeeds 3 times with ~20% peak headroom, choose the smallest succeeding profile. If concurrent runs show MemAvailable below 10% for 30s, memory full PSI avg10 >5%, or sustained swapping with >50% latency increase, enable a heavy concurrency cap before considering a total budget. Stop the test before host OOM.
6. Pass all lab task IDs to `cleanup`. It fails on any delete or verification error and only tears down after all IDs are confirmed gone.
