# 🧪 Installer Crash-Testing & QA Harness 

This unified file merges the full **crash-testing plan**, **Toxiproxy integration**, and **ASAN hooks**, stripped of all HTML and style markup.  
It’s safe to copy directly into a single `.md` document or project wiki.  

---

## ⚠️ Safety Note
Perform **only in isolated test environments** (VMs, disposable devices, containers).  
Never on production systems. Always back up data first.

---

## 🧭 Structure Overview
Each test entry includes:  
**Goal → How to run → Commands → What to capture → Expected behavior → Mitigation**

---

## 1️⃣ Low Disk Space (Install Target)

**Goal:** Verify graceful failure when disk fills.  
**How:** Create a small loop-back filesystem.

```bash
fallocate -l 50M /tmp/loop50.img
mkfs.ext4 /tmp/loop50.img
mkdir /mnt/test_target
sudo mount -o loop /tmp/loop50.img /mnt/test_target
./setup-installer --target /mnt/test_target
```

**Capture:** installer.log, stderr, `df -h`, `dmesg`.  
**Expected:** Abort cleanly, rollback partial install.  
**Mitigation:** Pre-check free space, use temp dir rename, cleanup on failure.

---

## 2️⃣ Disk Write Errors / Read-Only FS

**Goal:** Test behavior if FS becomes read-only.  
**How:** Remount `ro` mid-install.

```bash
sudo mount -o remount,ro /mnt/test_target
```

**Capture:** stderr, `dmesg`.  
**Expected:** Write ops fail gracefully.  
**Mitigation:** Catch I/O errors; transactional updates.

---

## 3️⃣ Low Memory / OOM

**Goal:** Observe under memory limits.  
**How:** Run via `systemd-run` or cgroups.

```bash
sudo systemd-run --scope -p MemoryMax=200M ./setup-installer --target /mnt/test_target
```

**Capture:** `dmesg`, stderr, core dumps.  
**Expected:** Allocation failures, clean abort.  
**Mitigation:** Handle alloc errors, free caches.

---

## 4️⃣ High CPU / Starvation

**Goal:** Test under CPU contention.  
**How:** Run `stress-ng` while installing.

```bash
stress-ng -c $(nproc) -l 80 &
./setup-installer --target /mnt/test_target
```

**Capture:** logs, `top` output.  
**Expected:** Slower ops, timeouts.  
**Mitigation:** Use backoff & retries.

---

## 5️⃣ Network Faults / Partial Downloads

**Goal:** Ensure proper error handling.  
**How:** Inject faults via `tc` or Toxiproxy.

```bash
sudo tc qdisc add dev eth0 root netem delay 200ms loss 10%
sudo tc qdisc del dev eth0 root netem
```

**Capture:** HTTP logs, partial files.  
**Expected:** Detect and abort incomplete downloads.  
**Mitigation:** Resume support, checksum verification.

---

## 6️⃣ Corrupt Installer Package

**Goal:** Verify corruption handling.  
**How:** Modify bytes.

```bash
truncate -s -100 package.tar.gz
```

**Capture:** checksum failure logs.  
**Expected:** Abort safely.  
**Mitigation:** Enforce checksum validation before unpack.

---

## 7️⃣ Permission Denied / Owner Mismatch

**Goal:** Ensure permission checks.  
**How:**

```bash
sudo mkdir -p /mnt/test_perm
sudo chown root:root /mnt/test_perm
sudo chmod 500 /mnt/test_perm
./setup-installer --target /mnt/test_perm
```

**Capture:** stderr.  
**Expected:** Clear EACCES error.  
**Mitigation:** Pre-check write access.

---

## 8️⃣ Race Conditions / Concurrent Installs

**Goal:** Detect shared resource races.  
**How:**

```bash
for i in 1 2 3 4; do ./setup-installer --target /mnt/test_target & done
wait
```

**Capture:** corruption, lock contention.  
**Expected:** Either locked or clean failure.  
**Mitigation:** Use flock/atomic ops.

---

## 9️⃣ File Descriptor Exhaustion

```bash
ulimit -n 64
./setup-installer --target /mnt/test_target
```

**Expected:** EMFILE errors handled safely.

---

## 🔟 Locale / Unicode / Path Edge Cases

**Goal:** Ensure safe handling of long/unicode paths.

```bash
mkdir -p "/mnt/test_target/测试-ファイル-Δ"
./setup-installer --target "/mnt/test_target/测试-ファイル-Δ"
```

---

## 11️⃣ SELinux / AppArmor Contexts

**Goal:** Ensure compatibility under enforced security.  
**How:** Run under enforcing mode.  
**Capture:** `ausearch -m AVC`.  
**Mitigation:** Detect & warn user.

---

## 12️⃣ Unexpected Environment (Missing ENV)

```bash
env -i PATH=/usr/bin ./setup-installer --target /mnt/test_target
unset HOME; ./setup-installer --target /mnt/test_target
```

**Expected:** Clear failure, not crash.

---

## 13️⃣ Crash Reproduction (Sanitizers)

**Goal:** Pinpoint memory bugs.

```bash
cmake -S . -B build -DCMAKE_C_FLAGS="-fsanitize=address,undefined -g -O1"
cmake --build build
./build/setup-installer --target /mnt/test_target
```

---

## 14️⃣ Fuzzing Config Parsers

**Goal:** Trigger parser crashes.  
**How:** Use AFL.

```bash
afl-fuzz -i seeds/ -o findings/ -- ./installer-parser @@
```

---

## 15️⃣ Simulated Power Loss

**Goal:** Test atomic install.  
**How:** Kill VM/process mid-install.

```bash
pkill -9 setup-installer
```

**Expected:** Rollback or resume next run.

---

## 🧩 Crash Evidence Collection

```bash
ulimit -c unlimited
echo '/tmp/core.%e.%p' | sudo tee /proc/sys/kernel/core_pattern
gdb /path/to/binary core.<pid> -batch -ex "thread apply all bt" -ex "quit" > backtrace.txt
```

Windows:  
`procdump -e -ma -x .\dumps setup-installer.exe`

---

## 🧰 Test Harness Automation

1. Boot disposable VM/container.  
2. Inject fault (disk/netem/ulimit).  
3. Run installer.  
4. Collect logs & traces.  
5. Store artifacts with metadata.

---

## 🧾 Severity Mapping

| Level | Example | Action |
|:--|:--|:--|
| Info | Abort cleanly | Display recovery instructions |
| Recoverable | Partial work | Auto-rollback script |
| Unrecoverable | Corruption | Restore backup image |

---

## 🧱 Pre-Testing Checklist

1. Validate disk, permissions, env.  
2. Write to temp paths, rename on success.  
3. Lock for single writer.  
4. Emit structured logs (JSON).  
5. Add `--rollback` and `--diagnose` modes.  

---

# 🧩 1. Toxiproxy Integration

Add to `installer_test_harness.py`:

```python
def test_toxiproxy(installer, outdir, toxiproxy_host="127.0.0.1", toxiproxy_port=8474, proxy_name="installer_http", duration_s=20):
    """Runs installer through a Toxiproxy-induced network fault."""
    import requests, subprocess, time
    from pathlib import Path

    logfile = Path(outdir) / "toxiproxy_run.log"
    api = f"http://{toxiproxy_host}:{toxiproxy_port}"

    try:
        # Create proxy
        r = requests.post(f"{api}/proxies", json={
            "name": proxy_name,
            "listen": "0.0.0.0:8666",
            "upstream": "8.8.8.8:80"
        })
        if r.status_code not in (200, 201, 409):
            raise RuntimeError(f"Toxiproxy setup failed: {r.text}")

        print(f"[TEST] inducing latency for {duration_s}s")
        requests.post(f"{api}/proxies/{proxy_name}/toxics", json={
            "name": "latency_downstream",
            "type": "latency",
            "stream": "downstream",
            "attributes": {"latency": 500, "jitter": 100}
        })
        requests.post(f"{api}/proxies/{proxy_name}/toxics", json={
            "name": "bandwidth_upstream",
            "type": "bandwidth",
            "stream": "upstream",
            "attributes": {"rate": 50}
        })

        # Run installer
        with open(logfile, "w") as f:
            proc = subprocess.Popen([installer, "--target", outdir], stdout=f, stderr=subprocess.STDOUT)
            time.sleep(duration_s)
            if proc.poll() is None:
                proc.kill()

        requests.delete(f"{api}/proxies/{proxy_name}/toxics/latency_downstream")
        requests.delete(f"{api}/proxies/{proxy_name}/toxics/bandwidth_upstream")

    except Exception as e:
        print(f"[ERR] Toxiproxy test failed: {e}")
    finally:
        try:
            requests.delete(f"{api}/proxies/{proxy_name}")
        except Exception:
            pass

    return str(logfile)
```

**Run it:**

```bash
docker run -d -p 8474:8474 -p 8666:8666 ghcr.io/shopify/toxiproxy
sudo python3 installer_test_harness.py --installer ./setup-installer --tests toxiproxy --confirm
```

---

# ⚙️ 2. ASAN Hooks (AddressSanitizer Support)

Add helper to rebuild instrumented binary:

```python
def rebuild_with_asan(source_dir, build_dir="build_asan"):
    """Rebuild project with ASAN/UBSAN instrumentation."""
    import os
    from subprocess import run
    os.makedirs(build_dir, exist_ok=True)
    cmds = [
        f"cmake -S {source_dir} -B {build_dir} -DCMAKE_BUILD_TYPE=RelWithDebInfo "
        f"-DCMAKE_C_FLAGS='-fsanitize=address,undefined -g -O1' "
        f"-DCMAKE_CXX_FLAGS='-fsanitize=address,undefined -g -O1'",
        f"cmake --build {build_dir} -j$(nproc)"
    ]
    for c in cmds:
        run(c, shell=True)
    print('[ASAN] build complete:', build_dir)
    return os.path.join(build_dir, "setup-installer")
```

Run test with ASAN enabled:

```python
def test_asan(installer_path, outdir):
    """Runs ASAN-instrumented binary and captures sanitizer output."""
    import subprocess, os
    from pathlib import Path
    logfile = Path(outdir) / "asan_run.log"
    env = os.environ.copy()
    env["ASAN_OPTIONS"] = f"log_path={Path(outdir)/'asan_crash.log'}:detect_leaks=1"
    with open(logfile, "w") as f:
        subprocess.run([installer_path, "--target", outdir], stdout=f, stderr=subprocess.STDOUT, env=env)
    return str(logfile)
```

**Usage:**

```bash
asan_installer=$(python3 -c 'import your_harness; print(your_harness.rebuild_with_asan("./installer-src"))')
sudo python3 installer_test_harness.py --installer ./build_asan/setup-installer --tests asan --confirm
```

---

# 🧾 Summary Table

| Feature | Purpose | Key Commands |
|:--|:--|:--|
| 🧪 **Toxiproxy Test** | Reproducible network chaos (latency, disconnects) | `docker run ghcr.io/shopify/toxiproxy` → `--tests toxiproxy` |
| ⚙️ **ASAN Hooks** | Detect memory bugs, buffer overflows | Build with `-fsanitize=address,undefined`; run `--tests asan` |
| 📦 **Combined QA Workflow** | Full chaos + instrumentation testing | Run Toxiproxy → Harness Suite → Collect ZIP |

---

**Optional Next Steps**

- 📦 Package the harness and scripts into a single ZIP for offline QA.  
- 🐳 Or build a Docker environment including:
  - Python, systemd, Toxiproxy client
  - GCC/Clang with ASAN enabled
  - Log collector + archive uploader

---

✅ End of File — Complete Unified Crash-Testing & QA Suite (Markdown Edition)
