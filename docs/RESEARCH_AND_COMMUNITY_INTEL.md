# Technical Knowledge Base & Mac Diagnostic Workflows

This document consolidates diagnostic telemetry from Mac test runs and architectural blueprints for automated workflows.

---

## 2. Mac Test Run Diagnostic Log & Progression Directory

| Run | Stalled At | Error / GPU Loc Sig | Root Cause | Resolution |
| :--- | :--- | :--- | :--- | :--- |
| **Run 9** | Fence `3766 → 3767` | Empty BVH Descriptors | BVH acceleration structure descriptor all zeroes (`0x0`); traversal reading unmapped memory. | Commit `929aa933`: Return immediate ray miss (`uint4(0x7F800000u, 1.0f, 0, 0)`) when address is zero. |
| **Run 10** | Fence `3706 → 3707` | `GPU Loc Sig: 921cc4ae`<br>Crash at `+0x23cf683` (write to `0x0`) | Three P1 blockers from commit `4ab1596c`:<br>1. CPU fence advance (`job.fence.Signal`) causing use-after-free.<br>2. Staging buffer drop on put-back.<br>3. Oversized texture upload starvation. | Commit `9db09892`: Reverted CPU signaling; kept upload staging alive until GPU fence; allowed at least 1 texture per submit. Added command list stall logging. |
| **Run 11** | Fence `3760 → 3761` | `GPU Loc Sig: 7333478d`<br>Crash at `+0x23cf683` (20s watchdog) | Advanced +54 fences past Run 10. Queue stalled on `ExecuteIndirect` preceded by 11 compute dispatches; D3DMetal read argument buffer before writes drained. | Commit `35f3915b`: Wrapped `ExecuteIndirect` with a 256-byte buffer transition `COMMON → INDIRECT_ARGUMENT → COMMON` (upstream `9486494d`). |
| **Run 12** | Pending Test | Target: Advance past 3761 into 3D world | Built and published in `v0.1.0-stage6.4-indirect-barrier-test.1`. | Tests whether indirect arguments drain properly under D3DMetal. |

### The `+0x23cf683` Watchdog Mechanism
* The recurring exception `0xc0000005` in `game_scarlett_master.exe+0x23cf683 (write at address 0x0)` with vtable `+0x71b6308` is **not a memory corruption bug in XCL**.
* It is the game's internal **20-second GPU watchdog**. When the GPU stops advancing fences for exactly 20 seconds, thread 440 intentionally triggers a null-pointer dereference to force Breakpad (`http_upload.cc`) to capture a minidump with a `GPU Loc Sig`.

---

## 3. Infrastructure & Agent Orchestration Blueprints

### A. Automated Mac Headless Test Script
To run tests automatically on a Mac without manual GUI clicks:
```bash
#!/bin/bash
# automated_runner.sh
export XCL_TRACE_GPU_STALL=1
export XCL_ACTIVITY=1
export XCL_DUMP_THREADS_AT=150,160,165,175

# Run with a 3.5 minute timeout
timeout 210 wine64 xcl.exe run "C:\Games\YourTitle\title.exe" > run.stdout 2>&1

# Parse results
FENCE_LINE=$(grep "bottom-of-pipe writes still pending" xcl.log | tail -1)
LOC_SIG=$(grep "GPU Loc Sig" xcl.log | tail -1)

echo "Result: $FENCE_LINE | $LOC_SIG"
```

### B. University S200 Cluster Bridge (Bypassing Air-Gaps)
1. **Firewall / HTTPS Test:**
   * Universities often block SSH (port 22) but allow HTTPS (port 443).
   * Verify using: `git ls-remote https://github.com/utkarshxdev/xcl-mac.git`. If this works, push via HTTPS + Personal Access Token (PAT).
2. **NFS Shared Home Directory Bridge:**
   * If compute nodes are strictly isolated from the internet, run a watcher on the **Login Node** (which has internet) while the AI agent runs in `tmux` on the **Compute Node**:
   ```bash
   # On Login Node:
   while true; do
     if [ -f /home/user/project/.push_trigger ]; then
       cd /home/user/project && git push origin $(git rev-parse --abbrev-ref HEAD)
       rm -f .push_trigger
     fi
     sleep 15
   done
   ```
3. **Tailscale (Userspace Mode):**
   * If outgoing UDP/HTTPS is permitted, install Tailscale in user mode (`curl -fsSL https://tailscale.com/install.sh | sh`) to SSH into the cluster remotely from outside campus without needing university VPN.
