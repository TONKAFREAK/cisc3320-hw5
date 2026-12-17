# HW5 · Memory allocator

CISC 3320 Operating Systems

Use Python 3.10 or newer. No third-party packages are required.

Run `python3 allocator.py --size 1000` and type `alloc A 200`, `alloc B 150`,
`free A`, `map`, `stats`, `policy best` and `exit` on separate lines.

The heap is an address-ordered list of named blocks and holes. Every byte in
`[0, capacity)` belongs to exactly one block. First-fit picks the lowest-address
hole that fits, best-fit the smallest such hole, and worst-fit the largest.
Equal-sized holes resolve to the lowest address. Allocation splits off any unused
tail. Free merges adjacent holes on either side, so the list never contains two
consecutive holes. Exact fits leave no zero-length block. Allocating a live name
or using a nonpositive size fails before mutation. Previously freed names distinguish
double frees from unknown names and can be allocated again.

External fragmentation is `1 - largest_hole / total_free`, defined as zero when
the pool has no free bytes. `Allocator.alloc()` and `Allocator.free()` return the
affected allocation so callers can display or reuse that result.
