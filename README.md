# Hi, I’m Michael Nguetsa

I’m a backend engineer exploring LLM inference. I’m interested in how serving systems can reuse computation and reduce the time people wait for a response and even reduce inference costs.

## [KVCue](https://github.com/mnguetsa/kvcue) · Selective KV Cache Prefetching for Long-Context LLM Conversations

I built KVCue to use the time someone spends typing to prepare a conversation’s KV cache on an idle vLLM worker. The draft stays on the client.

I [tested KVCue on 2x NVIDIA A100 GPUs](https://mnguetsa.github.io/kvcue/benchmarking/#a100-streaming-tests), one per vLLM version. Across 100 matched trials on vLLM 0.36, KVCue cut the average wait for the first token by **59.3%** (126.5 ms to 51.5 ms) with a fully evicted 7,680-token history and one second of notice. In a separate [Qwen trace simulation](https://mnguetsa.github.io/kvcue/benchmarking/#qwen-conversation-replay), the average reduction was **11.0%** across 1,419 long-history follow-ups.

[Documentation](https://mnguetsa.github.io/kvcue/) · [Quickstart](https://mnguetsa.github.io/kvcue/quickstart/) · [Integration examples](https://mnguetsa.github.io/kvcue/recipes/) · [Results and limitations](https://mnguetsa.github.io/kvcue/benchmarking/) · [Deployment](https://mnguetsa.github.io/kvcue/deployment/)
