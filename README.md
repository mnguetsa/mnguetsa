# Hi, I’m Michael Nguetsa

I study distributed LLM inference. When the worker holding a conversation’s KV cache is busy, is it faster to wait for it, transfer the cache to another worker, or recompute it there?

| Project | What it is | Result |
| --- | --- | --- |
| [KVCue](https://github.com/mnguetsa/kvcue) | A hint from the chat client could let a worker prefetch KV blocks from shared storage while you type your next message. When memory and network bandwidth are limited, can client-driven prefetching and cache-aware routing reduce tail latency and redundant computation? |  |
