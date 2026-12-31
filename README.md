# Hi, I’m Michael Nguetsa

I’m a backend engineer exploring how AI systems can reuse work from earlier messages to answer faster.

## [KVCue](https://github.com/mnguetsa/kvcue) · Faster replies in long conversations

When you return to a long chat, the server may need to read the conversation again before it can reply. I built KVCue so the server can get a head start when you begin typing. Your draft stays on your device.

### How much sooner did the reply appear?

I tested KVCue on **2x NVIDIA A100 GPUs**. Each GPU ran a different version of vLLM, the software that runs the model. I measured the time from pressing **Send** to seeing the reply start.

Each row averages **100 matched trials**. For each of 100 simulated chats, I compared the same follow-up with and without a typing signal one second before Send. Before each run, the chat history was cleared from the server’s cache. Another request arrived at Send.

| Chat length (tokens) | vLLM | No hint | KVCue default | KVCue tuned | Shorter wait |
| ---: | --- | ---: | ---: | ---: | ---: |
| 2,048 | 0.35 | 127.0 ms | 125.5 ms | 104.6 ms | **17.6%** |
| 2,048 | 0.36 | 60.4 ms | 59.7 ms | 50.7 ms | **16.0%** |
| 4,096 | 0.35 | 148.0 ms | 103.3 ms | — | **30.2%** |
| 4,096 | 0.36 | 89.9 ms | 52.5 ms | — | **41.7%** |
| 7,680 | 0.35 | 156.2 ms | 101.5 ms | — | **35.0%** |
| 7,680 | 0.36 | 126.5 ms | 51.5 ms | — | **59.3%** |

KVCue skips chats shorter than **4,096 tokens** by default. At 2,048 tokens, I ran each chat once more with a lower limit (**tuned**). The longer chats already qualified, so they needed no extra run. **Shorter wait** shows how much time preparing the chat saved compared with no hint.

[Documentation](https://mnguetsa.github.io/kvcue/) · [Quickstart](https://mnguetsa.github.io/kvcue/quickstart/) · [Integration examples](https://mnguetsa.github.io/kvcue/recipes/) · [Results and limitations](https://mnguetsa.github.io/kvcue/benchmarking/) · [Deployment](https://mnguetsa.github.io/kvcue/deployment/)
