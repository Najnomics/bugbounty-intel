# xint-4-vulnerabilities-gvisor-escape

- **Source URL:** https://xint.io/blog/4-vulnerabilities-that-enabled-a-gvisor-escape
- **Fetched:** 2026-12-10
- **Researcher:** farazsth98
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

# 4 Vulnerabilities That Enabled a gVisor Escape: Defense in Depth in the AI Era

AI agents execute shell commands, install packages, and directly handle external code in response to user requests. In July 2026, OpenAI models participating in an internal OpenAI cybersecurity evaluation circumvented isolation controls, gained internet access, and compromised parts of OpenAI's internal research infrastructure and [Hugging Face's systems](https://xint.io/blog/one-month-on-since-the-huggingface-hack-what-have-we-learned-about-ai-threats-and-autonomous-defense-296407). The [<u>incident</u>](https://openai.com/index/hugging-face-incident-and-the-road-ahead/) showed that a containment failure can extend beyond a test environment and lead to the compromise of external infrastructure. As agents gain more permissions and autonomy, sandboxes become more than execution environments. They become critical security boundaries that prevent untrusted code from reaching the host.

From this perspective, the Xint team analyzed open-source gVisor, which is widely regarded as a strong container isolation technology. The team discovered and chained four vulnerabilities, demonstrating that an ordinary attacker-controlled OCI image could read and write the host root block device and execute code as UID 0 on the host. No special flags or additional configuration were required. Using [Xint](https://xint.io/products/xint-platform), researcher Taisic Yun discovered and reported these vulnerabilities.

## **TL;DR**

| Item | Details | 
|---|---|
| Discovered and reported by | Taisic Yun ([<u>@taisic\_</u>](https://x.com/taisic_)) using  Xint | 
| Attack starting point | An attacker-controlled OCI image running in gVisor | 
| Additional requirements | No special flags or additional configuration | 
| Affected versions | gVisor `release-20261019.0` through `release-20261109.0` | 
| Final impact | Read and write access to the host root block device, followed by root (UID 0) code execution on the host | 
| Patched release | `release-20261130.0` | 

## **1. Why Sandboxing Matters More in the AI Era and Why Xint Focused on gVisor**

[AI agents run shell commands](https://xint.io/blog/ai-agent-security-vulnerabilities), install packages, and directly handle external files and development tools. They may also execute code that was not written by the user or operator, so their execution environments must be designed on the assumption that the code cannot be trusted.

These environments commonly use standard containers such as Docker and containerd, or hardened container technologies such as gVisor and microVMs. Their implementations and costs differ, but they share the same goal: preventing a mistaken or malicious agent action from spreading to the host or other tenants.

Standard containers generally share most host kernel resources. [A vulnerability in the host kernel can therefore lead directly to a container escape](https://xint.io/blog/copy-fail-pod-to-host). Technologies such as gVisor were developed to create a stronger boundary between the container and the host kernel by implementing a separate userspace kernel and isolating filesystem access.

Hardened container technologies are commonly used by services that must let untrusted users run arbitrary code on their systems. One example is the web version of ChatGPT, which uses gVisor to isolate containers when a user request requires computing resources.

**The four vulnerabilities in this research show that even a hardened container sandbox can still be vulnerable to a container escape. When chained, these vulnerabilities allowed a container escape in the default gVisor configuration simply by running an attacker-controlled image, without special flags or additional configuration.**

Demand for AI agents is growing, and [AI is also helping uncover a growing number of zero-days](https://xint.io/blog/nginx2root-remote-code-execution). Viewed in this context, the gVisor findings show that the question is not which isolation technology is in use, but whether the system is designed so the next layer can stop an attack when one defensive layer fails.

The [<u>gVisor Security Model</u>](https://gvisor.dev/docs/architecture_guide/security/) explains that a sandbox cannot replace a secure system architecture. [<u>Google's defense-in-depth principles introduced by the gVisor project</u>](https://gvisor.dev/blog/2020/09/18/containing-a-real-vulnerability/) also recommend combining distinct defensive layers.

## **2. How gVisor Isolates Containers**

| Main component | Role | 
|---|---|
| `runsc` | The OCI runtime entry point that creates the sandbox and manages its execution state. | 
| `Sentry` | A userspace kernel that handles guest system calls. | 
| `Gofer` | A separate process that mediates host filesystem access and passes required FDs to the Sentry. | 
| `systrap stub` | A host process that contains the guest application's code and address space. | 
| `sysmsg thread` | Runs application code inside the systrap stub and notifies the Sentry through shared memory when a system call or fault occurs. | 
| `syscallThread` | A dedicated thread that performs host system calls requested by the Sentry, including changes to mappings in the stub address space. | 
| `DirectFS` | A filesystem access method that reduces Gofer RPCs by letting the Sentry perform file operations directly with host FDs received from the Gofer. | 

### **2.1. Standard Containers and gVisor**

Standard Linux containers separate processes and resources with namespaces, cgroups, capabilities, and LSMs. However, the host Linux kernel handles system calls made inside the container directly. A host kernel vulnerability can therefore lead to a container escape.

To defend against this risk, gVisor places a userspace kernel called the Sentry between the application and the host kernel. When the application invokes a system call such as `open()`, `clone()`, or `mmap()`, the Sentry handles it and requests only the necessary operations from the host kernel in a restricted form.

### **2.2. How systrap Handles System Calls**

With systrap, a stub process containing the guest address space runs on the host, and a `sysmsg thread` inside that stub executes the application code. gVisor first uses the host's Syscall User Dispatch to intercept application system calls and falls back to seccomp when it's unavailable. System call requests are sent to the Sentry through shared memory.

A system call is handled as follows.

1. The guest application invokes a system call.
2. The `sysmsg thread` writes the system call information and execution state to shared memory.
3. The Sentry reads and handles the request.
4. If an actual host operation is required, the Sentry performs it directly or asks systrap's dedicated thread to perform it.
5. The result is written to shared memory and application execution resumes.

The systrap-specific `MemoryFile`, `systrap-memory`, stores guest execution contexts, work queues, `sysmsg thread` stacks, and related data. The Sentry and stub each map the regions they need. They use the mapped regions to exchange requests and execution state directly.

`MemoryFile` also stores the results of host system calls executed by systrap's dedicated `syscallThread`. In the chain, the Sentry uses ptrace to read the target thread's return register, which contains either the PID returned by `clone()` or the listener FD returned by `seccomp()`.

### **2.3. Gofer and DirectFS**

When the guest invokes a system call such as `open()`, `read()`, or `write()`, the Sentry handles the path and permission checks. Files in the container root filesystem or a bind mount reside on the host filesystem, so the Sentry's result must be connected to an actual host file operation.

The Gofer is a separate process responsible for this work. It opens the filesystems exposed to the container on the host and performs file operations requested by the Sentry. The Sentry and Gofer exchange requests and results through RPC.

DirectFS is not a separate process. It's a filesystem access method used by the Sentry. When DirectFS is enabled, the Gofer passes the Sentry a host FD that refers to a mount point during initial mounting. Using that FD, the Sentry represents each host file as a `directfsInode` and performs most later file operations directly. This reduces the need for a Gofer RPC on every file operation.

The `controlFD` field in `directfsInode` stores the host FD that refers to the file.

```
// https://github.com/google/gvisor/blob/760b80785dc53311d4c87bd2de167525a99709c1/pkg/sentry/fsimpl/gofer/directfs_inode.go#L96-L101
type directfsInode struct {
    inode
    // controlFD is the host FD to this file. controlFD is immutable until
    // destruction, which is synchronized with dentry.handleMu.
    controlFD int
}
```
The Sentry process owns the `controlFD`, and DirectFS uses it as the base for host system calls such as `openat()`.

### **2.4. How Security Assumptions Became an Exploit Chain**

gVisor is designed so that the guest can use only shared memory managed by the Sentry and validated host objects. These vulnerabilities allowed the attacker to modify the stub's host system call requests through a mapping that remained accessible after release, then made the Sentry treat unrelated processes and FDs as objects it had created. Finally, an FD number retained by DirectFS was reused for a different host object, causing DirectFS to open an unvalidated object and enabling arbitrary code execution on the host.

The four vulnerabilities bypass the following assumptions in sequence.

1. No writable mapping should remain for a released shared memory region.
2. The PID returned by `clone()` should identify the child process that was just created.
3. A seccomp listener FD should have only one owner.
4. When DirectFS opens an FD, it should refer to the same object that was previously validated.

As a result, a shared memory use-after-free (UAF) led to process identification errors and FD reuse. The chain ultimately created a writable mapping of the host block device and enabled arbitrary code execution as root on the host.

## **3. How Four Bugs Formed a Container Escape Chain**

### **3.1. Bug 1: A Writable Mapping Remains After Failed sysmsg Initialization**

After a shared memory region is released, no writable mapping to it should remain in any process. However, the mapping in the host child process whose initialization failed is not removed, allowing the attacker to overwrite the region even after it's reallocated as system call request memory.

```
// https://github.com/google/gvisor/blob/760b80785dc53311d4c87bd2de167525a99709c1/pkg/sentry/platform/systrap/subprocess.go#L1183-L1283
fr, err := s.memoryFile.Allocate(uint64(sysmsg.PerThreadSharedStackSize), opts)
if err != nil {
    return fmt.Errorf("failed to allocate a new stack: %w", err)
}
defer func() {
    if !success {
        // Returns only the MemoryFile reference without unmapping the host child process.
        s.memoryFile.DecRef(fr)
    }
}()
// Creates a writable mapping in the host child process.
err = sysThread.mapStack(sysmsgStackAddr, false)
// A later error can occur while setting the registers.
setArchSpecificRegs(sysThread, tregs)
if err := p.setRegs(tregs); err != nil {
    // The mapping in the host child process remains even on this failure path.
    return fmt.Errorf("ptrace set regs failed: %w", err)
}
```
If `setRegs()` fails after a writable stack has been mapped into the host child process, cleanup removes the Sentry-side mapping, releases the `MemoryFile` reference, and returns the stack ID. The VMA left in the child process remains usable even after the same region is allocated again.

This lets the attacker execute host system calls allowed by the stub's existing seccomp filter, such as `clone()`, `mmap()`, and `seccomp()`, with attacker-controlled arguments.

### **3.2. Bug 2: An Unverified System Call Return Value Becomes the New Stub PID**

The new stub PID should be verified as the child created by the most recent `clone()`. This bug allows the attacker to register the PID of a prepared process, 56 in this chain, as a legitimate stub.

```
// https://github.com/google/gvisor/blob/760b80785dc53311d4c87bd2de167525a99709c1/pkg/sentry/platform/systrap/subprocess_linux.go#L283-L312
pid, err := t.syscallIgnoreInterrupt(
    ®s,
    unix.SYS_CLONE,
    arch.SyscallArgument{Value: uintptr(unix.CLONE_FILES | unix.CLONE_PARENT | uintptr(unix.SIGCHLD))},
    arch.SyscallArgument{Value: 0},
    arch.SyscallArgument{Value: 0},
    arch.SyscallArgument{Value: 0},
    arch.SyscallArgument{Value: 0},
    arch.SyscallArgument{Value: 0})
if err != nil {
    return nil, fmt.Errorf("creating stub process: %v", err)
}
// Does not compare the return value with the child PID from a kernel fork event.
_, err = unix.Wait4(int(pid), nil, unix.WALL|unix.WUNTRACED, nil)
// Does not verify the stop state returned by wait.
childT := &thread{
    // Uses the unverified PID as the identifier of the new stub.
    tgid: int32(pid),
    tid:  int32(pid),
}
```
Using Bug 1, the attacker installs a host seccomp filter on the original stub. The filter blocks the `clone()` injected into that stub by the Sentry with `SECCOMP_RET_TRAP`, so no child process is created. The Sentry instead interprets the system call number 56 left in RAX as the return value. The code does not check whether a child process was actually created and uses this value as the PID of the new stub. This lets the attacker register an attacker-controlled process as the new stub.

### **3.3. Bug 3: Two Objects Own One seccomp Listener FD**

When gVisor initializes a stub's `syscallThread`, it stores the return value of `seccomp(...)` as the listener FD. The code passes this value to `os.NewFile()` without verifying that the current call created a new FD. As a result, two objects can claim ownership of the same raw FD.

```
// https://github.com/google/gvisor/blob/760b80785dc53311d4c87bd2de167525a99709c1/pkg/sentry/platform/systrap/syscall_thread.go#L151-L164
fd, err := t.thread.syscallIgnoreInterrupt(
    &t.thread.initRegs,
    seccomp.SYS_SECCOMP,
    arch.SyscallArgument{Value: uintptr(linux.SECCOMP_SET_MODE_FILTER)},
    arch.SyscallArgument{Value: uintptr(linux.SECCOMP_FILTER_FLAG_NEW_LISTENER)},
    arch.SyscallArgument{Value: stubSyscallRules})
if err != nil {
    return nil, err
}
errno := hostsyscall.RawSyscallErrno(unix.SYS_IOCTL, fd, linux.SECCOMP_IOCTL_NOTIF_SET_FLAGS, linux.SECCOMP_USER_NOTIF_FD_SYNC_WAKE_UP)
if errno != 0 {
    // Does not return an error even if the listener-only ioctl fails.
    t.thread.Debugf("failed to set SECCOMP_USER_NOTIF_FD_SYNC_WAKE_UP")
}
// Assigns an unverified FD to a new object.
return os.NewFile(fd, "seccomp_notify"), nil
// https://github.com/google/gvisor/blob/760b80785dc53311d4c87bd2de167525a99709c1/pkg/sentry/platform/systrap/subprocess.go#L529-L539
if s.syscallThread != nil {
    if s.syscallThread.seccompNotify != nil {
        // Another object referring to the same FD can also close this slot.
        s.syscallThread.seccompNotify.Close()
    }
}
```
Using the same idea as in Bug 2, the attacker blocks `seccomp()`, which requests a new listener, with `SECCOMP_RET_TRAP`. The Sentry then reads the system call number 317 left in RAX as the return value. Because the code passes this value to `os.NewFile()` without verifying that it's a newly created listener FD, the legitimate stub and the attacker-controlled stub each become owners of FD 317.

After the first object closes FD 317, a DirectFS `controlFD` is allocated the same number. When the second object closes FD 317 again, it closes the DirectFS FD. If another directory containing a host block device node is then assigned FD 317, the cached `controlFD` now refers to that directory.

### **3.4. Bug 4: DirectFS Opens a Data FD Before Checking the File Type**

Bug 3 causes `controlFD` to refer to a directory containing host block device nodes. This directory is used as the base for `openat()`, while the object actually opened is a block device inside it. DirectFS supports regular files, directories, symbolic links, character devices, sockets, and FIFOs, but rejects block devices. However, it calls `openat(..., O_RDWR)` before checking the type of the newly opened object, so a writable block device FD exists briefly before the check rejects it.

```
// https://github.com/google/gvisor/blob/760b80785dc53311d4c87bd2de167525a99709c1/pkg/sentry/fsimpl/gofer/directfs_inode.go#L253-L284
flags |= hostOpenFlags
openFD, err := unix.Openat(parent.inode.impl.(*directfsInode).controlFD, d.name, int(flags), 0)
if err != nil {
    return noHandle, err
}
// An O_RDWR FD is created before the file type is checked.
cu := cleanup.Make(func() {
    // An unsupported file type is closed only after it has already been opened.
    _ = unix.Close(openFD)
})
defer cu.Clean()
var stat unix.Stat_t
if err := unix.Fstat(openFD, &stat); err != nil {
    return noHandle, err
}
// Block devices are rejected here.
if err := checkSupportedFileType(stat.Mode); err != nil {
    return noHandle, err
}
if got, want := stat.Mode&unix.S_IFMT, i.inode.fileType(); got != want {
    return noHandle, unix.ESTALE
}
```
The exploit opens the root block device to read and write the host root filesystem directly. The later check rejects the block device, but before the FD is closed, the attacker process maps it with `MAP_SHARED|PROT_WRITE`. Once the mapping exists, its VMA retains a kernel reference to the block device, allowing the root block device to remain readable and writable even after the FD is closed.

### **3.5. From a Writable Block Device to Host Root Execution**

Once the attacker obtains the writable root block device, the host filesystem can be modified without passing through guest VFS or path permission checks. By modifying a file that the host will execute, the attacker can escape the container and execute code with host root (UID 0) privileges.

## **4. Patches and Follow-up Report**

### **4.1. Affected and Patched Versions**

- Affected versions: `release-20261019.0` through `release-20261109.0`
- Recommended version: `release-20261130.0` or later

| Bug | Related patch | 
|---|---|
| Bug 1 | [<u>#18072</u>](https://github.com/gvisor/gvisor/pull/18072) systrap: Avoid stub thread stack reuse when thread setup fails | 
| Bug 2 | [<u>#18073</u>](https://github.com/gvisor/gvisor/pull/18073) systrap: Use `PTRACE_O_TRACEFORK` to find new stub processes' PID | 
| Bug 3 | [<u>#18074</u>](https://github.com/gvisor/gvisor/pull/18074) systrap: check that seccomp notify FDs map one-to-one to stub threads | 
| Bug 4 | [<u>#15597</u>](https://github.com/gvisor/gvisor/pull/15597) directfs: Reopen host FDs through procfs' self/fd instead of by name | 

[<u>release-20261130.0</u>](https://github.com/google/gvisor/releases/tag/release-20261130.0) includes fixes for Bugs 1, 2, and 3 and blocks the four-bug escape chain described in this post.

### **4.2. Patch Results for the Four Bugs**

Bug 1, Bug 2, and Bug 3, reported by Taisic Yun ([<u>@taisic\_</u>](https://x.com/taisic_)), were patched in [<u>#18072</u>](https://github.com/gvisor/gvisor/pull/18072), [<u>#18073</u>](https://github.com/gvisor/gvisor/pull/18073), and [<u>#18074</u>](https://github.com/gvisor/gvisor/pull/18074), respectively.

Bug 4 occurred in a DirectFS code path similar to an issue previously reported by **Mohammed Hanan M T P** and **Parsa Babadi**. In both cases, looking up a cached file again by its parent `controlFD` and filename could open a different host object. Because #15597, which removes this lookup path, was already being prepared, Bug 4 was treated as a duplicate. The fix was included in [<u>#15597</u>](https://github.com/gvisor/gvisor/pull/15597).

However, the #15597 patch was incomplete. We found a vulnerability that bypasses it and submitted an additional report. The issue is currently under vendor review.

Separately, the same release included #16485, which introduced device cgroup restrictions to prevent unauthorized access to host devices, providing an additional layer of defense against the final stage of our exploit chain.

## **5. Disclosure and Patch Timeline**

- Oct 24, 2026: We discovered the four vulnerabilities and the complete attack chain connecting them.
- Nov 3, 2026: We reported the vulnerabilities to the gVisor team.
- Nov 17, 2026: `release-20261116.0`, which includes patch #15597, was released.
- Nov 30, 2026: #18072, #18073, and #18074, which fix Bugs 1, 2, and 3, were merged into gVisor master.
- Dec 2, 2026: `release-20261130.0`, which includes patches #18072, #18073, and #18074, was released.
- Dec 2, 2026: We submitted an additional report for a newly discovered vulnerability that bypasses #15597. It's currently under vendor review.

## **6. Beyond a Single Defensive Layer: Defense in Depth**

AI agents execute shell commands and external code, and they access files, networks, and credentials. Because neither the inputs provided to these agents nor their execution results can be fully trusted, sandboxing is essential. A sandbox is only the first line of defense. It cannot replace the rest of the security architecture.

AI agent platforms are now facing a problem that hyperscale cloud providers have spent years addressing: how to run untrusted workloads for different customers on shared infrastructure without allowing one tenant to reach another. Companies building agent sandboxes should apply the same lesson and treat the sandbox runtime as one layer in a broader security architecture.

This gVisor escape chain demonstrates that point. After bypassing runtime isolation, the attack reached host FDs and a block device. Without another defense layer, this led to host root code execution. Separate controls must protect mounts, devices, networks, credentials, tenants, and hosts so that the next stage of an attack can still be stopped even if the sandbox is compromised.

One example of this layered approach is [<u>GKE</u>](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/security-overview). In addition to runtime isolation, GKE uses IAM and RBAC, Workload Identity, network policies, node VMs, and the control plane as separate security layers. [<u>GKE Sandbox</u>](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/sandbox-pods) also offers gVisor and per-Pod microVMs as options with different levels of isolation.

Security teams and operators should therefore look beyond checking each defensive layer in isolation and verify that a failure in one layer cannot spread across the entire system.

- Are application and tool permissions, execution environments, authentication and authorization, networks, data, and infrastructure boundaries independent from one another?
- If one layer is compromised, does the next layer prevent access to sensitive data, management systems, and other tenants?
- Are there any single points of failure, such as shared administrative privileges, long-lived credentials, or a flat network, that could collapse several layers at once?
- After detecting a compromise, can the organization revoke privileges, isolate the affected scope, and restore operations in a clean environment?

Defense in depth is not simply about increasing the number of defensive layers. The system must have independent boundaries that fail in different ways, so the next layer can stop an attack when one layer fails.

## **References**

### **Security Models and Operational Examples**

### **Patches and Releases**

- <u>#18072: systrap: Avoid stub thread stack reuse when thread setup fails</u>
- <u>#18073: systrap: Use PTRACE\_O\_TRACEFORK to find new stub processes' PID</u>
- <u>#18074: systrap: check that seccomp notify FDs map one-to-one to stub threads</u>
- <u>#15597: directfs: Reopen host FDs through procfs' self/fd instead of by name</u>
- <u>gVisor release-20261130.0</u>
