Prepares an octobox for GPU workloads: the NVIDIA drivers and container toolkit, k3s with the nvidia runtime as its default, and the NVIDIA device plugin.

It does not deploy vLLM. octostar-singlenode does, from the profile named by `vllm.profile` in its `local-env.yaml` (qwen3827 or qwen435); the operator guide's [Local LLM (vLLM)](https://install.octostar.com/docs/operator-guide/gpu/#local-llm-vllm) section describes the profiles, and [how it takes over a vLLM this playbook deployed before](https://install.octostar.com/docs/operator-guide/gpu/#take-over-an-existing-vllm), keeping the box's node port only when `vllm.nodePort` names it.

## Setup ansible environment
```bash
python3 -m venv .venv
source .venv/bin/activate
ansible-galaxy collection install -r requirements.yml
```

## Run ansible playbook

```bash
ansible-playbook -i inventory --extra-vars "target_host=octobox03" octobox.yml
```
