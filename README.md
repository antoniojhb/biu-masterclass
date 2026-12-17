# From Large Language Models to AI Agents
## Practical laboratory: AI Research Assistant

The class demonstrates five stages: baseline LLM, retrieval, RAG, tool use, and a bounded agent. The notebook is `BIU_LLM_to_AI_Agents.ipynb`. Open it from the extracted project folder. Keep both JSON files beside it.

### Target environment

- Ubuntu/Linux, Python 3.12, NVIDIA RTX 3050 6 GB VRAM.
- Phi-4-mini-instruct, NF4 4-bit weights, SDPA attention.
- CPU-based sentence-transformer embeddings.
- CUDA-enabled PyTorch installed separately; package constraints are in `requirements.txt`.

For a fresh virtual environment, create it with Python 3.12, install a compatible CUDA build of PyTorch from https://pytorch.org/get-started/locally/, then `python -m pip install -r requirements.txt`. Register the environment as a Jupyter kernel and open JupyterLab in this directory. The model and embedding encoder download from Hugging Face on their first use. Authentication is not required for public repositories, although anonymous requests may be rate-limited.

### Before running the Masterclass

1. Run `nvidia-smi`. Shut down other Jupyter kernels holding model weights.
2. Check available VRAM. The notebook requires at least 4.5 GiB free before model loading, although actual demand depends on driver and model/library versions.
3. Execute the notebook top to bottom using one Jupyter kernel. Do not rerun the model-loading cell without restarting the kernel.
4. Confirm output from Stages 3, 4, and 5 on the actual classroom computer. Do not treat syntax validation as an end-to-end GPU test.
5. Preserve the notebook outputs for the live lecture. If a live inference run fails, the previously captured output should be labeled as a recorded execution, not a fresh model result.

### Design

Stages 4 and 5 use **constrained model-directed action selection**. The language model scores a small list of valid application-defined operations; Python binds and executes the tool arguments. This differs from unrestricted JSON generation, which was unreliable in the earlier local run. Stage 5 still makes sequential decisions based on returned search results and records every tool execution in `stage5_agent_trace.json`.

The first standalone response is a recorded inference. The papers are represented by research summaries, not full PDF text. Source URLs are in `curated_corpus.json`.

### Verification status

Notebook format, Python syntax, selected code paths, and ZIP integrity are checked in the authoring environment. **A complete run with Phi-4-mini on the target RTX 3050 has not been performed here.** It must be checked on the classroom machine.

### Complete rehearsal (classroom computer)

Run `python rehearsal_check.py` from the extracted project folder. It executes all notebook cells in a fresh kernel, verifies saved results and confirms that the agent inspected a paper and generated an answer. It writes `BIU_Rehearsal_Executed.ipynb` with the outputs. This is an actual execution check, not a simulated agent run. The check must be performed on the GPU-equipped computer.
