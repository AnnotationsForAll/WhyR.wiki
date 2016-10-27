Here is a table of LLVM instructions WhyR can correctly model.

| Key |
|---|
| :white_check_mark: Full support |
| :asterisk: Partial support |
| :no_entry_sign: No support |

| Instruction | Support? | Notes |
|---|---|---|
| `ret` | :white_check_mark: |  |
| `br` | :white_check_mark: |  |
| `switch` | :white_check_mark: |  |
| `indirectbr` | :asterisk: | Does not support indirectbrs on block addresses generated from outside functions. |
| `invoke` | :no_entry_sign: |  |
| `resume` | :no_entry_sign: |  |
| `catchswitch` | :no_entry_sign: |  |
| `catchret` | :no_entry_sign: |  |
| `cleanupret` | :no_entry_sign: |  |
| `unreachable` | :white_check_mark: |  |
| `add` | :white_check_mark: |  |
| `fadd` | :white_check_mark: |  |
| `sub` | :white_check_mark: |  |
| `fsub` | :white_check_mark: |  |
| `mul` | :white_check_mark: |  |
| `fmul` | :white_check_mark: |  |
| `udiv` | :white_check_mark: |  |
| `sdiv` | :white_check_mark: |  |
| `fdiv` | :white_check_mark: |  |
| `urem` | :white_check_mark: |  |
| `srem` | :white_check_mark: |  |
| `frem` | :white_check_mark: |  |
| `shl` | :white_check_mark: |  |
| `lshr` | :white_check_mark: |  |
| `ashr` | :white_check_mark: |  |
| `and` | :white_check_mark: |  |
| `or` | :white_check_mark: |  |
| `xor` | :white_check_mark: |  |
| `extractelement` | :white_check_mark: |  |
| `insertelement` | :white_check_mark: |  |
| `shufflevector` | :white_check_mark: |  |
| `extractvalue` | :white_check_mark: |  |
| `insertvalue` | :white_check_mark: |  |
| `alloca` | :white_check_mark: |  |
| `load` | :white_check_mark: |  |
| `store` | :white_check_mark: |  |
| `fence` | :no_entry_sign: |  |
| `cmpxchg` |:no_entry_sign:  |  |
| `atomicrmw` | :no_entry_sign: |  |
| `getelementptr` | :white_check_mark: |  |
| `trunc` | :white_check_mark: |  |
| `zext` | :white_check_mark: |  |
| `sext` | :white_check_mark: |  |
| `fptrunc` | :white_check_mark: |  |
| `fpext` | :white_check_mark: |  |
| `fptoui` | :white_check_mark: |  |
| `fptosi` | :white_check_mark: |  |
| `uitofp` | :white_check_mark: |  |
| `sitofp` | :white_check_mark: |  |
| `ptrtoint` |:white_check_mark:  |  |
| `inttoptr` | :white_check_mark: |  |
| `bitcast` | :asterisk: | Only supports pointer-to-pointer casts. |
| `addrspacecast` | :no_entry_sign: |  |
| `icmp` | :white_check_mark: |  |
| `fcmp` | :white_check_mark: |  |
| `phi` | :white_check_mark: |  |
| `select` | :white_check_mark: |  |
| `call` | :asterisk: | Does not support recursion. Does not support indirect function calls. |
| `va_arg` | :no_entry_sign: |  |
| `landingpad` |:no_entry_sign:  |  |
| `catchpad` | :no_entry_sign: |  |
| `cleanuppad` | :no_entry_sign: |  |