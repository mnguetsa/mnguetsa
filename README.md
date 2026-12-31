# Hi, I’m Michael Nguetsa

I’m a backend engineer working on LLM inference. I’m interested in how serving systems can reuse computation and reduce the time people wait for a response.

## [KVCue](https://github.com/mnguetsa/kvcue) · Selective KV Cache Prefetching for Long-Context LLM Conversations

When someone returns to a long conversation, the inference worker may have evicted its KV cache. I built KVCue to test whether a typing or resume signal gives an idle worker enough time to prepare that history before the next message arrives. The draft stays on the client.

In six paired tests on A100 GPUs with fully evicted 7,680-token histories, advance preparation reduced the average wait for the first token from **191 ms to 75 ms**. Across a simulated mix of 43,058 requests, the average gain was **about 1%**. That gap is why KVCue checks history length, cache residency and worker load before prefetching.

The Python SDK and HTTP service work with vLLM. Shadow mode lets engineers see which hints would trigger preparation before enabling it.

[Quickstart](https://github.com/mnguetsa/kvcue#quickstart) · [Results and limitations](https://github.com/mnguetsa/kvcue#results) · [Deployment](https://github.com/mnguetsa/kvcue#deployment)
