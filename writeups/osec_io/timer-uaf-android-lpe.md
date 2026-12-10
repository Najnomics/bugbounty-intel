# timer-uaf-android-lpe

- **Source URL:** https://osec.io/blog/timer-uaf-android-lpe/
- **Fetched:** 2026-12-10
- **Researcher:** osec_io
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

# Core kernel bug to Android LPE: exploiting a timer UAF for reliable arbitrary read and write

[Hrvoje Mišetić](/authors/hrvoje/)

[#linux](/tags/linux/)

[#mobile](/tags/mobile/)

[#exploitation](/tags/exploitation/)

The fix for CVE-2022-50095 only covered exec’s success path. We found a failure path that leaves a freed POSIX timer queued, and turned the resulting use-after-free into reliable arbitrary kernel read and write on Android.


A bug in the core Linux kernel can affect almost every Linux-based system, and Android is perhaps the most interesting target among them. We recently found such a bug and wrote an Android exploit that turns a timer use-after-free (UAF) into reliable arbitrary read and write in the kernel.

## Finding the bug

You may have seen the recent [wp2shell](https://www.slcyber.io/research/exploit-brokers-pay-500000-for-a-wordpress-rce-i-found-one-with-gpt5-6) exploit. Its bug was found with a modified version of [the prompt](https://cdn.openai.com/pdf/04d1d1e4-bc75-476a-97cf-49055cd98d31/cdc_prompt.pdf) used to solve the Cycle Double Cover conjecture. Given that success, we adapted the same prompt to see whether it could find a bug in core Linux code. This is the prompt we used:

We ran it with GPT-5.6 Sol, and after a few hours it returned an intriguing result.

## The bug

The bug wasn’t entirely new. It had been reported before as [CVE-2022-50095](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/commit/?id=541840859ace9c2ccebc32fa9e376c7bd3def490), but the patch for it was incomplete.

The patch description explains the core of the bug:

When a non-leader thread calls `execve`, `de_thread` (`[1]`) swaps its PID with the thread group leader’s. The timers still point to the old PID, which no longer resolves, while their timerqueue nodes stay linked to the execing task.

The patch added the call to `posix_cpu_timers_exit` (`[2]`), which removes the timers from the queue. However, several calls between `de_thread` and `posix_cpu_timers_exit` can fail. When one does, `begin_new_exec` jumps to the `out` label and skips `posix_cpu_timers_exit` entirely.

In that case the timers are still queued when `exit_itimers` frees them, and the same UAF as CVE-2022-50095 occurs. So we needed a way to make one of the calls after `de_thread` and before `posix_cpu_timers_exit` fail.

## Note

Another researcher later found and reported this bug independently. It was fixed in [this commit](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/fs/exec.c?id=acb03d3881818581052924a9bbbe92b8741ed448).

### Triggering the UAF

We chose to make `exec_mmap` fail:

At `[1]`, it calls `mmap_read_lock_killable`, which returns `-EINTR` if a fatal signal is pending, as the comment says. The error propagates up to `begin_new_exec`, and `posix_cpu_timers_exit` is skipped.

To trigger the UAF, then, we call `execve` from a non-leader thread, detect when `de_thread` has swapped the PIDs, and send a fatal signal such as `SIGKILL` to the process before `mmap_read_lock_killable` returns.

`mmap_read_lock_killable` takes the lock with `down_read_killable` (`[1]`):

To win the race between `de_thread` and `mmap_read_lock_killable`, the exploit runs several processes that share the victim’s `mm`. They repeatedly take `mm->mmap_lock` for writing through `mprotect`, which blocks `down_read_killable` long enough for another process to detect the PID swap and send `SIGKILL`.

To detect the swap, the exploit repeatedly calls `tgkill()` with signal `0` on the execing thread’s old TID. Once the call returns `ESRCH`, that TID no longer exists in the thread group, which means `de_thread` has swapped the TIDs and released the previous leader.

Reaping the child then produces this KASAN report:

## Exploit

As the KASAN report shows, the UAF happens in `timerqueue_del`:

Here `node` has already been freed, and `timerqueue_del` only touches its `.node` field, a `struct rb_node`. There are three uses:

1. `RB_EMPTY_NODE` reads the freed node and checks whether `node.__rb_parent_color == node`. If so, the kernel prints a warning. Nothing else of interest happens here.
2. `rb_erase_cached` receives the node as its first argument and follows its fields while removing it from the red-black tree. A crafted node gives us more useful memory corruption primitives, as we’ll see later.
3. `RB_CLEAR_NODE` sets `node.__rb_parent_color` to the address of `node`. That is a UAF write, and a heap address leak if the freed node is reclaimed by an allocation we can read from.

So we need to reclaim the freed `k_itimer` with an allocation whose bytes we control, to forge a fake node, and that we can read back, to leak its address.

### Reclaiming the k\_itimer

`k_itimer` objects come from their own dedicated cache, `posix_timers_cache`, so we can’t simply free a timer and reclaim its slot with an object from a different cache.

The cross-cache technique solves this. The [original writeup](https://ruia-ruia.github.io/2022/08/05/CVE-2022-29582-io-uring/#crossing-the-cache-boundary) also covers the allocator internals, which we skip here. The idea is to release the whole page that holds the freed timer back to the buddy allocator, so that when another cache requests a new page, the allocator hands out the page containing our victim timer.

The page reaches the buddy allocator through two partial lists. The CPU partial list is a per-CPU list of slabs that are partially or fully free. The node partial list holds the same kind of slabs but is shared by all CPUs on a memory node.

The victim slab first enters the CPU partial list (`[1]`). It moves to the node partial list only when another slab overflows the CPU partial list (`[2]`, `[3]`):

Before a slab joins the node partial list, the kernel checks whether it is empty, meaning every timer in it is free. If it is empty and the node partial list already holds enough slabs, the slab is discarded and its page goes back to the buddy allocator, which is the outcome we want (`[1]`, `[2]`):

The kernel also tracks one *active* slab per CPU, and the active slab never takes this path. That is easy to avoid: fill the victim slab completely, then allocate into a new slab so that the new one becomes active.

#### Cross-cache

## Note

On our target, the CPU partial list holds 4 slabs and the node partial list’s minimum is 5 slabs.

To illustrate, assume both partial lists start empty.

A slab is only discarded if it is empty (`!slab->inuse`) *and* the node partial list already holds enough slabs (`n->nr_partial >= s->min_partial`). So we first need at least 5 slabs on the node partial list.

We start by filling the CPU partial list:

Then we keep freeing slabs. When the fifth slab is freed, it tries to enter the full CPU partial list:

The list overflows, so the kernel moves the existing slabs from the CPU partial list to the node partial list:

Then it inserts the new slab into the CPU partial list:

The node partial list now holds 4 slabs, one short of 5. We free more slabs to overflow the CPU partial list again. When the ninth slab tries to enter it:

The list overflows again. The kernel moves its slabs to the node partial list and inserts the ninth slab into the CPU partial list:

With 8 slabs on the node partial list, the check `n->nr_partial >= s->min_partial` now passes. We free 2 more slabs and every object in the victim slab. The CPU partial list is now full and includes the empty victim slab:

Finally, we free one more slab to overflow the CPU partial list:

The kernel tries to move the victim from the CPU partial list to the node partial list:

The victim is empty and the node partial list has enough slabs (`!slab->inuse && n->nr_partial >= s->min_partial`), so the victim never joins the node partial list. It is discarded instead.

We also used one of [SLUBStick](https://www.usenix.org/system/files/usenixsecurity24-maar-slubstick.pdf)’s ideas to find the exact slab boundaries through a timing side channel. There is an [example in the SLUBStick repository](https://github.com/isec-tugraz/SLUBStick/tree/main#basic-leakage-1-exploit), but the idea is simple: time each allocating syscall until one is noticeably slower. A slow call usually means the kernel had to allocate a whole new slab for that object, which marks the exact boundary.

This isn’t required, and it adds complexity to the exploit. But it makes the cross-cache attack more precise: we know exactly which `objs_per_slab` timers sit in the victim slab, so we can empty it more consistently.

#### SLUBStick

As described, we time the allocating syscall until one call is slower:

This worked, but we saw many outliers that followed a regular pattern. We were detecting two sets of boundaries, because `timer_create` makes two allocations:

It first allocates the `k_itimer` itself from `posix_timers_cache` (`[1]`). It then calls `sigqueue_alloc` (`[2]`), which allocates a `sigqueue` object from the `sigqueue` cache:

On our target, `posix_timers_cache` holds 31 objects per slab:

The `sigqueue` cache holds 51:

Because the two counts differ, we could tell which cache had needed a new slab and track only the `posix_timers_cache` boundaries.

#### Finding a suitable reclaiming allocation

As mentioned earlier, the reclaiming allocation must meet two requirements:

1. We control its bytes.
2. We can read its contents back.

It also has to be an order-1 allocation, because `posix_timers_cache` uses order-1 slabs:

We could instead try to get the discarded order-1 page split into two order-0 pages, but we found no reliable way to do that and dropped the idea.

We settled on `sk_buff` page fragments. On the `AF_UNIX` `SOCK_STREAM` send path, `unix_stream_sendmsg` calls `alloc_skb_with_frags`. It does so for small and large sends alike, but the loop below only runs when `data_len` is nonzero, which here means the payload exceeds `SKB_MAX_HEAD`. The part of the payload beyond that limit goes into page fragments.

At `[1]`, the loop lowers the order until it fits the remaining data, then `alloc_pages` at `[2]` allocates pages of that order. This gives us the order-1 allocation we need, and it meets both requirements: we fully control the data, and `recv(MSG_PEEK)` reads it back without consuming it.

### Forging a fake rb\_node

As mentioned, the UAF happens in `timerqueue_del`, which only touches the `k_itimer`’s `rb_node`. The interesting path is the freed node passing through `rb_erase_cached` into `__rb_erase_augmented`.

`__rb_erase_augmented` reads and writes through the node’s `rb_node` pointers while removing it from the tree. We found no path to an unconstrained write-what-where, but we did find a write of `NULL` to an arbitrary address.

#### Arbitrary NULL write

At `[1]`, `__rb_erase_augmented` reads our forged `node.rb_left` into `tmp`:

If `tmp` is not `NULL` and `child` (our forged `node.rb_right`) is, the kernel writes `node.__rb_parent_color` into `tmp->__rb_parent_color` (`[2]`). So if we set `node.rb_left` to a target address and `node.rb_right` to `NULL`, the kernel writes the value of `__rb_parent_color` to that address.

We can’t set `__rb_parent_color` to an arbitrary value, though, because it also encodes the node’s parent pointer. `rb_next` and `__rb_change_child` decode the parent by clearing the low two bits and may dereference it, so an arbitrary value would also have to point to a valid parent `rb_node` with valid fields.

Setting `__rb_parent_color` to zero avoids those dereferences, which limits the value written to the `rb_left` address to `NULL`.

To get an arbitrary `NULL` write, we forge this `rb_node`:

The primitive works, but we still had no kernel address to aim it at.

#### Heap address leak

This step was simple. As mentioned earlier, `timerqueue_del` runs `RB_CLEAR_NODE` after removing the node:

This UAF write stores the node’s own address in its first field, `__rb_parent_color`. We perform one cross-cache, reclaim the page with an skb page fragment, and reap the child to trigger the UAF. Reading from the socket then returns our data along with the node’s address, which gives us the address of the skb page fragment.

For this step, we set every `rb_node` field in the reclaiming allocation to `NULL`. `__rb_erase_augmented` then follows none of the forged fields and does almost nothing, so we get the leak without needing an address beforehand.

To summarize so far: the exploit performs one cross-cache and reclaims the victim timer with an skb page fragment whose forged `rb_node` fields are all `NULL`. When the child is reaped, `RB_CLEAR_NODE` writes the node’s address into the fragment, and we leak it with `recv(MSG_PEEK)`. The exploit then triggers the bug again and performs another cross-cache. This time the victim timer is reclaimed with `rb_left` set to the target address, and the erase path writes `NULL` there.

### Where to write?

We now have the address of a page fragment we control and an arbitrary `NULL` write. What should we target?

We could free the page fragment with `recv` and reclaim it with an object that has an interesting field to overwrite. We didn’t search long, but we found no such object allocated at order 1. In the end, we didn’t need one.

On arm64, the location of the `struct page` for a linear-map kernel address can be calculated directly. Consider `virt_to_page`, which the arm64 kernel uses to find the `struct page` for a virtual address:

Expanding the macro gives:

## Note

Some of these constants depend on build-time configuration such as `CONFIG_ARM64_VA_BITS` and `CONFIG_PAGE_SHIFT`. They are fixed in the compiled kernel and can be recovered from a kernel image. The values shown here are for the Samsung Galaxy S25 kernel.

Every value in this calculation except the input address `x` is a build-time constant. So we can compute where our leaked page fragment’s `struct page` is and target it directly.

#### Targeting struct page

`struct page` has many fields, but the most interesting is `_refcount`. It counts references to the page, and when it reaches zero, the page goes back to the allocator:

If we can unbalance the refcount with our `NULL` write, we get a powerful page-level UAF primitive.

The `struct page` of our leaked page fragment starts with a refcount of `1`. We can’t zero the whole `_refcount` field, because the next `put_page` reaches `put_page_testzero`, which checks that the count is not already zero before decrementing it. If it is zero, `VM_BUG_ON_PAGE` triggers a kernel BUG:

We can partially overwrite it, though, if we first raise the refcount. Suppose we take 257 references to the page, bringing the refcount to `0x101`:

Now we point the arbitrary `NULL` write at `page._refcount + 1`. The refcount becomes 1 while we still hold 257 references:

Dropping any one reference makes `put_page` decrement the forged refcount from 1 to 0 and return the page to the allocator, while we still hold 256 references to it.

#### Incrementing page.\_refcount

We need a userspace operation that creates many independent references to the same page. The `tee` syscall duplicates data from one pipe into another without consuming or copying it. Internally, it calls:

`page_ref_inc` increments `page->_refcount`:

Our page starts out held by an skb, though, and `tee` only works on pipes. So we first use `splice` to move the socket data into a pipe without copying the skb page:

This creates a `pipe_buffer` that references the order-1 skb page fragment, and the source pipe now owns one reference to the page. We then call `tee` on `p[0]` to duplicate the data into another pipe, which increments `page._refcount`. Doing this 256 times brings the refcount to `0x101`:

Each destination pipe holds an independent reference, which we can release later by closing both of its file descriptors.

We can now raise the page refcount to `0x101` and use the `NULL` write to drop it to 1 while all 257 references remain. Closing one pipe then brings the count to zero and returns the page to the allocator, leaving 256 stale references.

Next, we reclaim the page with a victim object and close another stale reference, which frees the page again while the object is still live. Finally, we reclaim the page with controlled data and forge the victim object’s fields to get arbitrary read and write. That leaves the choice of victim object.

We wanted a dangling `pipe_buffer.page` reference. This known technique gives read and write access to a whole page and combines with [Dirty Pagetable](https://yanglingxi1993.github.io/dirty_pagetable/dirty_pagetable.html) to get an arbitrary write-what-where primitive.

However, ordinary pipe writes allocate order-0 data pages, and our freed page is still an order-1 allocation. We could try to get the allocator to split it into two order-0 pages, but as before, we had no reliable way to do that.

What if we could make the kernel treat our order-1 page as order-0?

#### Releasing the victim as order-0

The allocator manages memory in power-of-two groups of pages, so an order-1 allocation is two physically contiguous pages. `alloc_skb_with_frags` requests the order-1 fragment with `__GFP_COMP`, which tells the kernel to treat the two pages as a single compound page.

The first page is the *head* page. It holds the allocation’s refcount and is marked as compound with the `PG_head` flag. The second page is the *tail* page, and its metadata points back to the head.

Every physical page has a `struct page` in the `vmemmap` array, and consecutive physical pages have adjacent entries in it. So the head page’s `struct page` sits right next to the tail page’s.

The kernel overlays these adjacent `struct page` objects with a `struct folio`, and it reads the folio’s order from the first byte of `folio._flags_1`:

`folio._flags_1` aliases the tail page’s `flags` field, so in our case that byte holds `1`:

If we set that byte of the tail page’s `flags` to `0`, `folio_order` returns `0` and the kernel treats the allocation as order-0.

We do exactly that by triggering the bug once more and performing another arbitrary `NULL` write at the head page’s `memcg_data + 1`:

This write clears the upper bytes of `memcg_data` (if it is populated) and the low byte of the tail page’s `flags`. Together with the write at `_refcount + 1`, the two writes:

1. Change `_refcount` from `0x101` to `1`.
2. Make `folio_order` return `0`.
3. Clear all of `memcg_data`, so a partially corrupted pointer can’t panic the kernel when the page is freed.

### Arbitrary read and write

From here, getting arbitrary read and write is straightforward:

1. Drop one of the 257 references, freeing the page as order-0.
2. Spray pipe data pages to reclaim it.
3. Drop another stale reference, freeing the reclaimed page while a live `pipe_buffer.page` still points to it.
4. Combine the resulting page-level UAF with Dirty Pagetable to get arbitrary read and write.

The [original writeup](https://yanglingxi1993.github.io/dirty_pagetable/dirty_pagetable.html) explains Dirty Pagetable in detail. Here, the goal is to get the freed page, still referenced by `pipe_buffer.page`, reclaimed as a user page table. The dangling pipe reference then lets us read and write that page table, so we can replace the PTE for a userspace address we control with one that maps a physical page of our choice. Accessing that userspace address then reads or writes the chosen page.

Typical targets are kernel text pages, such as the code of `setresuid`, and kernel data pages, such as the page holding SELinux state. Some vendors add protections against this. Samsung, for example, uses RKP and KDP to protect selected kernel code and data, but bypassing those is out of scope for this post.

### Dealing with RCU

We haven’t mentioned yet that timers are freed through RCU. With RCU callback offloading, the callback doesn’t run on the CPU where it was queued. RCU hands it to an `rcuop` kernel thread, which the scheduler may run on another CPU.

This complicates the cross-cache step. The freed timers can land on another CPU’s partial list, which keeps the victim slab from being discarded and makes the attempt fail.

#### RCU offloading

If the `rcuop` thread moves to another CPU during the cross-cache, the victim slab ends up on an unknown CPU’s partial list. Worse, the victim timer is left in an invalid state, which almost always panics the kernel when the child is reaped and the UAF triggers.

One fix is to spray `objs_per_slab * cpu_partial_slabs` timers (here, `31 * 4`) on every CPU after the cross-cache and before reaping the child. This drains every CPU partial list and reclaims the victim slot with a valid timer object, restoring its fields. When the UAF then triggers, the state is valid, the kernel doesn’t panic, and we can simply retry.

This fix requires the exploit to pin itself to every CPU. That is possible from the `shell` context, but not from `untrusted_app` or `isolated_app` unless the app is in the `top-app` group.

Userspace can also influence where `rcuop` runs by keeping selected CPUs busy. We observed that on an idle device, the `rcuop` thread generally stays within the same set of CPUs that an `untrusted_app` or `isolated_app` can pin to.

In our tests, the app could pin to CPUs 0, 1, 4 and 5. Busy loops pinned to CPUs 0 and 1 pushed `rcuop` to CPU 4 or 5, where it often stayed for up to a minute.

We didn’t pursue this further. Our exploit assumes it can pin to every available CPU, as it can from `shell` or as a `top-app`.

The demo below shows the exploit gaining arbitrary read and write, then using it to set SELinux to permissive and get root:

The exploit is available on [GitHub](https://github.com/otter-sec/timer-uaf-lpe).

## Conclusion

The bug was first reported as CVE-2022-50095, but its patch only covered the path where exec succeeds. A failure after `de_thread` still left the freed timer queued and reproduced the same UAF. By combining three cross-cache operations, two arbitrary `NULL` writes and Dirty Pagetable, we turned it into arbitrary read and write in the Android kernel.

Thanks to [William Liu](https://www.willsroot.io/) for proofreading this post.
