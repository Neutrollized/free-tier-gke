# TPUs in GKE

## Plan
A link to the TPU planning guide can be found --> [here](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/plan-tpus#standard)

I chose the simplest and cheapest options to get started:
- on-demand
- TPU v5e (where the **e** is for efficiency/inference)
- uses the smallest machine type, `ct5lp-hightpu-1t` with just 1 TPU chip

> [!TIP]
> For the v5e chips, I tried `us-central1-a` first,
> but it's not always available.
> Your best bet is to use a region during its "sleeping" hours.


```console
Error: Error waiting for creating GKE cluster: TPU: Not all instances running in IGM after 35m4.988266378s. Expected 2, running 1, transitioning 1. Current errors: [GCE_STOCKOUT]: 1 nodes cannot be created due to lack of capacity. The missing nodes will be created asynchronously once capacity is available. You can either wait for the nodes to be up, or delete the node pool and try re-creating it again later.
```

> [!NOTE]
> Even though you can enable `tpu_spot = true`, it often hinders the scaling up
> of the TPU node pool in the small example I'm presenting 
> as preemption likelihood is higher of the smaller machine types.


### Demo
Apply the vLLM TorchTPU server YAML, `kubectl apply -f vllm-torchtpu-server.yaml` and be patient! Because this will be a cold start, it will take ~9 min. for the pod to be ready.
```sh
curl --noproxy '*' http://localhost:8000/v1/chat/completions \  
  -H "Content-Type: application/json" \
  -d '{
    "model": "google/gemma-4-E2B-it",
    "messages": [{"role": "user", "content": "Explain how TPUs accelerate matrix multiplication."}],
    "max_tokens": 512
  }'
```


```console
{"id":"chatcmpl-a4c4be7a113c9e83","object":"chat.completion","created":1796018028,"model":"google/gemma-4-E2B-it","choices":[{"index":0,"message":{"role":"assistant","content":"Tensor Processing Units (TPUs) are specialized hardware accelerators specifically designed to execute the massive amounts of parallel matrix multiplications that form the backbone of modern deep learning (like training and running large neural networks).\n\nThey achieve this acceleration through a combination of **specialized architecture, optimized data movement, and massive parallelism.**\n\nHere is a detailed breakdown of how TPUs accelerate matrix multiplication:\n\n---\n\n## 1. The Core Mechanism: Matrix Multiplication as a Dataflow\n\nMatrix multiplication ($\\text{C} = \\text{A} \\times \\text{B}$) is fundamentally a set of highly repetitive, independent arithmetic operations (multiplications and additions). TPUs are designed to execute these operations simultaneously across thousands of processing units.\n\n### A. Massive Parallelism (Systolic Array Architecture)\n\nThe key to TPU speed is the **Systolic Array**. This is the defining architectural feature of a TPU.\n\n* **What it is:** A systolic array is a network of interconnected processing elements (PEs) arranged in a grid (e.g., $N \\times N$).\n* **How it works for Matrix Multiplication:**\n    1. **Data Flow:** Input matrices ($\\text{A}$ and $\\text{B}$) and the resulting matrix ($\\text{C}$) are streamed into the array.\n    2. **Pipelining:** Data flows rhythmically through the array, like blood through the circulatory system (hence \"systolic\"). Each PE performs a simple multiplication and accumulation (MAC operation).\n    3. **Local Communication:** Data is passed directly from one adjacent PE to the next without needing to constantly access external, slower memory (like DRAM).\n    4. **Simultaneous Calculation:** Because every PE is performing a MAC operation concurrently, the entire matrix multiplication is computed in parallel across the entire array.\n\n**Analogy:** Imagine an assembly line. Instead of one worker doing all the steps for one matrix product, the systolic array is like thousands of workers, each performing one small piece of the calculation simultaneously, passing the partially computed result immediately to the next worker.\n\n### B. Specialized Arithmetic Units (MAC Units)\n\nTPUs are optimized to perform the core operation of deep learning: the **Multiply-Accumulate (MAC)** operation (i.e., $a \\times b + c$).\n\n* **High Density:** The hardware is packed densely with these specialized MAC units. This means a single TPU core can execute thousands of MAC operations per clock cycle.\n* **Fused Operations:** TPUs often combine","refusal":null,"annotations":null,"audio":null,"function_call":null,"reasoning":null},"logprobs":null,"finish_reason":"length","stop_reason":null,"token_ids":null,"routed_experts":null,"weight_versions":null}],"service_tier":null,"system_fingerprint":"vllm-0.33.0-5b0fc749","usage":{"prompt_tokens":17,"total_tokens":529,"completion_tokens":512,"prompt_tokens_details":null,"completion_tokens_details":null},"prompt_logprobs":null,"prompt_token_ids":null,"prompt_text":null,"kv_transfer_params":null,"ec_transfer_params":null,"metrics":null}
```

```console
(APIServer pid=1) INFO 11-30 05:53:56 [loggers.py:335] Engine 000: Avg prompt throughput: 1.7 tokens/s, Avg generation throughput: 51.2 tokens/s, Running: 0 reqs, Waiting: 0 reqs, TPU KV cache usage: 0.0%, Prefix cache hit rate: 0.0%
```
