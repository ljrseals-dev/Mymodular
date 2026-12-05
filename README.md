# mymodular

A small modular C compiler: a C-subset frontend, a mutable IR, optimization passes, and an interpreter. MIT licensed.

## Status
**Never compiled or run.** This tree was assembled by extracting code blocks from a document; the authoring environment had no C compiler. Expect build errors.

## Known gaps (files not in the source document)
These were part of the original tree and are missing here. You must supply them:
- `frontend/frontend.h`, `frontend/frontend.c`
- `pass/pass.h`
- `pass/constfold.c`, `pass/dce.c`, `pass/layout.c`
- `ir/parse.c` here is only the stub from the document.

`ir/util.h` was reconstructed.

## Known defects (found by review, not fixed here)
- IR_ALLOC / LOAD / STORE treat pointers as 32-bit in any native backend.
- Linear-scan intervals ignore loop back-edges unless live-in sets are used.
- `ir_func_remove_blocks` does not renumber branch targets.
- `ir_cfg_succ_count` and `ir_eval_*` prototypes must be added to the headers by hand.
- Division by zero is defined differently by interpreter and native code.

## Build (Termux or any Linux/macOS)
```sh
pkg install clang make    # Termux
make
```
Paste compiler errors back to your assistant to iterate.

## Notes
No telemetry or logging; errors go to stderr only.
