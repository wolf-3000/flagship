# C Programming Projects

> 🚧 **Planned.** No projects here yet.

Larger, multi-file C projects that come out of my [c-journey](https://github.com/wolf-3000/c-journey) study of C (following [Beej's Guide to C Programming](https://beej.us/guide/bgc/)). The small per-unit exercises stay in c-journey; anything big enough to be a real program goes here.

## Planned

| Project | Unlocked after | Status |
|---|---|---|
| RPN calculator | Unit 2 (pointers, arrays, strings) | Planned |
| Conway's Game of Life | Unit 2 | Planned |

More will be added as the units progress.

## Building

Each project will have its own folder and build instructions. All of them compile with warnings and sanitizers on:

```bash
gcc -Wall -Wextra -g -fsanitize=address,undefined ...
```
