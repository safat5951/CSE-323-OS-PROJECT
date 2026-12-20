# xv6 System Call Read Counter and Memory Protection
Download the XV6 modified zip file and run it in linux terminal

Extensions to the [xv6](https://github.com/mit-pdos/xv6-public) teaching operating system, built for **CSE323 – Operating Systems** (Section 07). The project adds system call auditing and page-level memory protection to the kernel.

## Features

| System call | Number | Description |
|---|---|---|
| `getreadcount(int flag)` | 22 | Returns how many times the system call selected by `flag` has been invoked since boot. |
| `mprotect(void *addr, int len)` | 23 | Marks `len` pages starting at `addr` as read-only. |
| `munprotect(void *addr, int len)` | 24 | Restores write access to `len` pages starting at `addr`. |

### How it works

- **Syscall counting:** A global array, `syscall_count[25]`, is indexed by system call number and incremented once in the central `syscall()` dispatcher in `syscall.c`. No individual syscall handler is modified. `getreadcount(flag)` accepts flags 1 to 24 and returns -1 otherwise.
- **Memory protection:** `mprotect()` and `munprotect()` in `vm.c` walk the process page table, clear or set `PTE_W` on each page, and reload CR3 to flush the TLB. The wrappers in `sysproc.c` reject non-positive lengths and addresses that are not page-aligned. Only present, user-accessible pages can be changed. `len` is a number of pages.
- **Fork inheritance:** Protection is inherited by child processes, because `copyuvm()` copies page flags. A write to an inherited read-only page raises a page fault (trap 14) and the child is killed.

## Files changed

| File | Change |
|---|---|
| `syscall.h`, `syscall.c` | New syscall numbers, table entries, `syscall_count[]` and the counting in the dispatcher |
| `sysproc.c` | `sys_getreadcount()`, `sys_mprotect()`, `sys_munprotect()` |
| `vm.c`, `defs.h` | `mprotect()` and `munprotect()` kernel helpers and prototypes |
| `user.h`, `usys.S` | User-space declarations and stubs |
| `test_readcount.c`, `test_mprotect.c`, `Makefile` | Test programs and their entries in `UPROGS` |

## Build and run

You need `gcc`, `make` and `qemu` (for example `qemu-system-i386`).

```bash
make clean
make
make qemu
```

Then, at the xv6 shell:

```
$ test_readcount
$ test_mprotect
```

## Example output

```
$ test_readcount
=== Syscall Counter Test ===
fork()  [flag=1]  : 4
read()  [flag=5]  : 54
kill()  [flag=6]  : 0
open()  [flag=15] : 26
write() [flag=16] : 710
close() [flag=21] : 25

$ test_mprotect
Before mprotect: OK
mprotect applied
pid 7 test_mprotect: trap 14 err 7 on cpu 0 eip 0x53 addr 0x3000--kill proc
Test 1 PASSED: child killed
Test 2 PASSED: write after munprotect OK
pid 8 test_mprotect: trap 14 err 7 on cpu 0 eip 0xae addr 0x3000--kill proc
Test 3 PASSED: child killed on inherited protection
```

The counts are system-wide and include all activity since boot, so absolute values vary between runs.

## Known limitations

- Counters are global, not per process.
- There is no spinlock around the counter increment, so concurrent increments on multiple CPUs could race.
- `mprotect()` and `munprotect()` are not atomic over a range: if a later page fails validation, earlier pages have already been changed.
- Edge cases such as address 0, the stack and addresses above the heap were not stress-tested.

## Future work

- Per-process syscall counts (a PID argument or a counter in `struct proc`)
- Spinlock or per-CPU counters for SMP safety
- Validate the full range before modifying any page table entry
- Copy-on-write `fork()`
- Execute-disable pages

## License

xv6 is distributed under the MIT license (see `LICENSE`). Original xv6 code © Frans Kaashoek, Robert Morris and Russ Cox.
