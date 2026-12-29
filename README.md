# Hi, I’m Michael Nguetsa

I’m exploring whether LLM servers can respond faster by loading a conversation’s KV cache while you type your next message.

| Project | What it is | Result |
| --- | --- | --- |
| [KVCue](https://github.com/mnguetsa/kvcue) | A Python testbed for KV cache reuse and request routing in distributed LLM serving | In a [1,000-request simulation](https://github.com/mnguetsa/kvcue/blob/7ac53bb58efd7a421c05ef6b5a52e19ed86e15ac/docs/baseline.md#capacity-check), doubling the cache per device from 64 to 128 MiB cut p95 time to first token by **21%** (101 → 80 ms). |
