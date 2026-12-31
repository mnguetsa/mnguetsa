# Hi, I’m Michael Nguetsa

I’m a backend engineer exploring LLM inference. I’m interested in how serving systems can reuse computation and reduce the time people wait for a response and even reduce inference costs.

## [KVCue](https://github.com/mnguetsa/kvcue) · Selective KV Cache Prefetching for Long-Context LLM Conversations

When someone returns to a long conversation, the inference worker may have evicted its KV cache. I built KVCue to test whether a typing or resume signal gives an idle worker enough time to prepare that history before the next message arrives. The draft stays on the client.

I measured the wait for the first token on **1,419 follow-ups across 675 conversations** in a simulation based on Alibaba’s Qwen trace. Each follow-up shared at least 7,680 tokens with the previous turn. Selective prefetching reduced the average wait by **11.0%** across those follow-ups and by **21.0%** when the entire history had been evicted.

In a separate experiment on idle A100 GPUs, preparing a fully evicted 7,680-token history before submission cut the average wait from **191 ms to 75 ms** (**60.5%**) across six paired tests.

I also ran [**100 paired trials per vLLM version**](https://github.com/mnguetsa/kvcue#results) on A100 GPUs with a second request streaming alongside each follow-up. Each pair used the same fully evicted 7,680-token history. I measured the average wait from Send to the first visible text, with and without a typing hint one second before Send.

| vLLM | Without hints | With KVCue | Improvement |
| --- | ---: | ---: | ---: |
| 0.35 | 170.9 ms | 104.5 ms | **38.9%** |
| 0.36 | 132.8 ms | 55.0 ms | **58.6%** |

KVCue used vLLM KV event sockets on a fixed worker for all 200 hints. I used eager execution for vLLM 0.35 and compiled execution for 0.36. [Measurements and confidence intervals](https://mnguetsa.github.io/kvcue/benchmarking/#a100-streaming-tests)

The Python SDK and HTTP service work with vLLM. Shadow mode lets engineers see which hints would trigger preparation. They can analyze metrics and decide whether kvcue is worth it in their deployment before enabling it in smart mode for it to act.

[Documentation](https://mnguetsa.github.io/kvcue/) · [Quickstart](https://mnguetsa.github.io/kvcue/quickstart/) · [Integration examples](https://mnguetsa.github.io/kvcue/recipes/) · [Results and limitations](https://mnguetsa.github.io/kvcue/benchmarking/) · [Deployment](https://mnguetsa.github.io/kvcue/deployment/)
