# Blueshift Assembly Memo

[Blueshift](https://learn.blueshift.gg) challenge `Assembly Memo`, solved in raw sBPF assembly:
an SPL-Memo-style program that logs its instruction data and returns success.

Five instructions, one syscall, no branches, no stack. This is the entire program:

```asm
.equ NUM_ACCOUNTS, 0x00
.equ DATA_LEN, 0x08
.equ DATA, 0x10
.globl entrypoint
entrypoint:
    ldxdw r0, [r1+NUM_ACCOUNTS]
    ldxdw r2, [r1+DATA_LEN]
    add64 r1, DATA
    call sol_log_
    exit
```

## How it works

At entry `r1` points to the runtime's serialized input region (vaddr `0x400000000`). The
challenge invokes the program with **zero accounts**, which collapses the layout to:

| offset | content |
|--------|---------|
| `0x00` | account count, `u64` (0 here) |
| `0x08` | instruction data length, `u64` |
| `0x10` | instruction data — the memo bytes |

`sol_log_` (the syscall behind `msg!`) takes `(r1 = pointer, r2 = length)`, so the program is
pure argument setup:

| register | use |
|----------|-----|
| `r1` | input pointer, bumped `0x10` to the memo bytes — first syscall arg |
| `r2` | memo length loaded from `0x08` — second syscall arg |
| `r0` | seeded with the account count (0 for this call, i.e. the success code); `sol_log_`'s own return value, also 0 on success, lands here before `exit` |

The memo is logged **in place** from the input region — no `sol_memcpy_`, no buffer, no stack
frame. Assembled, the program is five 8-byte instruction slots: 40 bytes of `.text`.

The fixed `0x08`/`0x10` offsets are only valid for a zero-account invocation. With accounts
present, instruction data floats behind the variable-length account records — my
`blueshift_assembly_slippage` and `blueshift_assembly_timeout` solutions do that arithmetic.

## Build and deploy

The repo is an [`sbpf`](https://github.com/deanmlittle/sbpf) scaffold. The only committed
source is `src/blueshift_assembly_memo/blueshift_assembly_memo.s`; there is no Makefile or
linker script because the CLI needs none, and build output in `deploy/` is gitignored.

```console
$ sbpf build     # assembles → deploy/blueshift_assembly_memo.so
$ sbpf deploy    # deploys with deploy/blueshift_assembly_memo-keypair.json
```

`sbpf test` / `sbpf e2e` run tests against the deployed program. To inspect the output:

```console
$ llvm-objdump -d --section=.text deploy/blueshift_assembly_memo.so
```

## Challenge interface

The challenge invokes the program with zero accounts and the memo bytes as raw instruction
data — the fixed `0x08`/`0x10` offsets encode exactly that layout.
