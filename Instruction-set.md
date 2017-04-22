The simulator is built based on Randal E. Bryant and David R. O'Hallarons description of the instruction set, in the book "Computer Systems, A Programmer's Perpective, Third Edition"[1], with the instruction `brk` added by [xsznix](https://github.com/xsznix/js-y86).

Below on table 1. you can see the full instruction set of this simulator.

### Table 1: Instruction set
|  # | Instruction | Byte length | Syntax      | Description                                                      |
| -- | ----------- | -----------:|:----------- |:---------------------------------------------------------------- |
|  0 | `halt`      |           1 |             | Halts the system                                                 |
|  1 | `nop`       |           1 |             | No operation                                                     |
|  2 | `rrmovq`    |           2 | `rA, rB`    | Moves the value of `rA` into `rB`                                |
|  3 | `irmovq`    |          10 | `V, rB`     | Moves the value of `V` into `rB`                                 |
|  4 | `rmmovq`    |          10 | `rA, D(rB)` | Moves the value of `rA` into the memory location defined by `rB` |
|  5 | `mrmovq`    |          10 | `D(rB), rA` | Moves the value of memory location defined by `rB` into `rA`     |
|  6 | `OPq`*      |           2 | `rA, rB`    | **See table 2**                                                  |
|  7 | `jXX`*      |           9 | `Dest`      | **See table 3**                                                  |
|  8 | `call`      |           9 | `Dest`      | Pushes the return address onto the stack and jumps to `Dest`     |
|  9 | `ret`       |           1 |             | Returns from call                                                |
| 10 | `pushq`     |           2 | `rA`        | Same as x86-64                                                   |
| 11 | `popq`      |           2 | `rA`        | Same as x86-64                                                   |
| 12 | `iOPq`*     |          10 | `V, rB`     | **See table 2**                                                  |
| 13 |             |             |             |                                                                  |
| 14 |             |             |             |                                                                  |
| 15 | `brk`       |           1 |             | Temporarily halts the system until the user manually starts it   |

### Table 2: Operation instructions
| `fn` | Instruction | Description                                    |
| ---- | ----------- |:---------------------------------------------- |
|    0 | `addq`      | Adds `rA` to `rB` and stores it in `rB`        |
|    1 | `subq`      | Subtracts `rA` from `rB` and stores it in `rB` | 
|    2 | `andq`      | Ands `rA` and `rB` and stores it in `rB`       |
|    3 | `xorq`      | XORs `rA` and `rB` and stores it in `rB`       |
|      |             |                                                |
|    0 | `iaddq`     | Adds `V` to `rB` and stores it in `rB`         |
|    1 | `isubq`     | Subtracts `V` from `rB` and stores it in `rB`  | 
|    2 | `iandq`     | Ands `V` and `rB` and stores it in `rB`        |
|    3 | `ixorq`     | XORs `V` and `rB` and stores it in `rB`        |

### Table 3: Branch instructions
| `fn` | Instruction | Description                       |
| ---- | ----------- |:----------------------------------|
|    0 | `jmp`       | Jumps to `Dest` unconditionaly    |
|    1 | `jle`       | Jumps to `Dest` if `(SF^OF)\|ZF`   | 
|    2 | `jl`        | Jumps to `Dest` if `SF^OF`        |
|    3 | `je`        | Jumps to `Dest` if `ZF`           |
|    4 | `jne`       | Jumps to `Dest` if `~ZF`          |
|    5 | `jge`       | Jumps to `Dest` if `~(SF^OF)`     | 
|    6 | `jg`        | Jumps to `Dest` if `~(SF^OF)&~ZF` |


## References:
 1. [Computer Systems, A Programmer's Perpective, Third Edition](https://www.amazon.com/gp/offer-listing/1292101768/?tag=wwwcampusboocom587-20&condition=new)