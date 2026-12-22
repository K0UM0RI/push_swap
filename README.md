# push_swap

An algorithmic sorting program in **C** that sorts a stack of integers using a restricted set of stack operations in as few moves as possible, accompanied by a **bonus `checker`** verifier—built at **1337 (42 Network)**.

## Overview

Given a list of unique integers on **Stack A** and an empty **Stack B**, `push_swap` computes and prints a short sequence of stack instructions (`sa`, `sb`, `ss`, `pa`, `pb`, `ra`, `rb`, `rr`, `rra`, `rrb`, `rrr`) that sorts Stack A in ascending order.

## Algorithm

![push_swap Algorithm Flow](./Diagram.webp)

1. **Input Parsing & Indexing** — Parses arguments (including space-separated strings), validates integer bounds and duplicates, and maps values to their sorted rank indices.
2. **Small-Stack Optimizations** — Dedicated minimal-move solvers for small inputs (`<= 5` elements).
3. **Sliding-Window Chunk Push (`A → B`)** — Uses a dynamic index range (`stacksize / 6` for `<= 100` elements, `stacksize / 12` for larger inputs) to partition elements into Stack B in a rough hourglass distribution while combining rotations (`rr`) whenever possible.
4. **Greedy Pull-Back (`B → A`)** — Repeatedly locates the maximum element in Stack B, rotates along the shortest path (`rb` vs. `rrb`), and pushes it back to Stack A.

## Project Structure

```text
push_swap/
├── push_swap.c        # Entry point & argument handling
├── initialization/    # Stack creation & validation
├── acions/            # Stack operations (push, swap, rotate, reverse rotate)
├── sorts/             # Small-stack & sliding-window sorting algorithms
├── checker_src/       # Bonus instruction verifier (reads ops from stdin)
├── get_next_line/     # Line reader used by checker
└── utils/             # Linked-list & string utilities
```

## Build & Run

### Compile `push_swap`

```bash
make
```

### Compile Bonus `checker`

```bash
make bonus
```

### Usage

```bash
# Output sorting instructions
./push_swap 4 67 3 87 23

# Count number of moves
./push_swap 4 67 3 87 23 | wc -l

# Verify correctness with the bonus checker
ARG="4 67 3 87 23"; ./push_swap $ARG | ./checker $ARG
# Output: OK
```

### Cleanup

```bash
make fclean
```
