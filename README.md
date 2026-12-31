# Hi, I’m Michael Nguetsa

I’m a backend engineer exploring LLM inference. I’m interested in how serving systems can reuse computation and reduce the time people wait for a response and even reduce inference costs.

## [KVCue](https://github.com/mnguetsa/kvcue) · Selective KV Cache Prefetching for Long-Context LLM Conversations

When someone returns to a long conversation, the inference worker may have evicted its KV cache. I built KVCue to test whether a typing or resume signal gives an idle worker enough time to prepare that history before the next message arrives. The draft stays on the client.

I [tested KVCue on **2x NVIDIA A100 GPUs**](https://github.com/mnguetsa/kvcue#results), one per vLLM version. Each row averages **100 matched trials**. For each of 100 simulated chats, I sent the same follow-up with and without a typing hint one second before Send. Each run started with the chat history cleared from the cache. I measured the wait from Send to the first visible text while another request ran alongside it.

| Chat length (tokens) | vLLM | No hint | KVCue default | KVCue tuned | Shorter wait |
| ---: | --- | ---: | ---: | ---: | ---: |
| 2,048 | 0.35 | 127.0 ms | 125.5 ms | 104.6 ms | **17.6%** |
| 2,048 | 0.36 | 60.4 ms | 59.7 ms | 50.7 ms | **16.0%** |
| 4,096 | 0.35 | 148.0 ms | 103.3 ms | — | **30.2%** |
| 4,096 | 0.36 | 89.9 ms | 52.5 ms | — | **41.7%** |
| 7,680 | 0.35 | 156.2 ms | 101.5 ms | — | **35.0%** |
| 7,680 | 0.36 | 126.5 ms | 51.5 ms | — | **59.3%** |

KVCue skips chats shorter than **4,096 tokens** by default. At 2,048 tokens, I also tested a lower limit. **Shorter wait** shows the savings over no hint, using the tuned setting at 2,048 tokens and the default for longer chats.

The Python SDK and HTTP service work with vLLM. Shadow mode lets engineers see which hints would trigger preparation. They can analyze metrics and decide whether kvcue is worth it in their deployment before enabling it in smart mode for it to act.

[Documentation](https://mnguetsa.github.io/kvcue/) · [Quickstart](https://mnguetsa.github.io/kvcue/quickstart/) · [Integration examples](https://mnguetsa.github.io/kvcue/recipes/) · [Results and limitations](https://mnguetsa.github.io/kvcue/benchmarking/) · [Deployment](https://mnguetsa.github.io/kvcue/deployment/)
