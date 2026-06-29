# tailroom

<p align="left">
<pre>
┌──────────────────────────────────────────────┐
│ headroom │   packet data   │   tailroom      │
└──────────────────────────────────────────────┘
                    tail →
</pre>
</p>

tailroom is the contiguous region after packet data in a packet buffer.

it is used to append headers or trailers without reallocating memory.

<pre>
RX:
[ alloc ]
┌──────────────────────────────┐
│ head | data | tailroom       │
└──────────────────────────────┘

TX:
push()
┌──────────────────────────────┐
│ head | expanded data | tail  │
└──────────────────────────────┘
</pre>

used in linux skb, xdp, af_xdp, dpdk.

if tailroom is wrong you corrupt memory or fall off fast path.

---

<pre>
// idea
data + tailroom == in-place packet growth
</pre>

<pre>
move pointers, not packets.
</pre>
