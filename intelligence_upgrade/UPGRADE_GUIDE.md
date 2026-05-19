# Gorilla HQ: Intelligence Upgrade Guide (v2)

This guide outlines how to integrate the new "Intelligence Upgrade" blueprints into the core Gorilla HQ architecture to level up the AI's reasoning, memory, and brand alignment.

## 1. Upgrading the Agentic Loop
**File:** `gorilla_core/agentic_loop.py`

### Integration Steps:
Add a `critique_phase` to your main loop. This phase uses the LLM to verify the `execute_phase` results against the agent's goal and persona.

```python
# In AgenticLoop class:
async def step_cycle(self, step):
    await self.execute_phase(step)

    # NEW: Self-Critique
    critique_prompt = f"Verify this result: {step.result} for task: {step.description}"
    step.critique = await self.llm.generate(critique_prompt)

    if "FAIL" in step.critique:
        await self.refine_phase(step)
    else:
        await self.verify_phase(step)
```

## 2. Implementing Semantic Memory Synthesis
**File:** `gorilla_core/memory.py`

### Integration Steps:
Instead of just storing raw logs, implement a background task that "compresses" history into behavioral insights.

```python
# Daily Cron Job / Background Task:
async def night_reflection(agent_id):
    history = await memory_v2.get_recent_logs(agent_id)
    insights = await llm.generate(f"Summarize behavioral patterns for {agent_id} from {history}")
    await memory_v2.update_persona_profile(agent_id, insights)
```

## 3. Brand-Aware Quality Gates
**File:** `gorilla_core/quality_gate.py`

### Integration Steps:
Replace basic text filters with the `QualityGateV2` judge.

```python
# Before publishing to TikTok/YouTube:
is_on_brand, reason = await quality_gate.evaluate_taste(video_caption, "social")
if not is_on_brand:
    video_caption = await quality_gate.refine_to_brand(video_caption, reason)
```

## 4. Improving the LoRA Training Pipeline
**Files:** `scripts/build_lora_dataset.py`, `scripts/train_alex_lora.py`

- **Reasoning Chains:** Capture the `thought_process` from the new `AgenticLoopV2` and include it in your training JSON as `<thought>...</thought>` tags. This trains the model to think before acting.
- **Taste Filtering:** Use the `QualityGateV2` to score your training data. Only train on examples with a "Brand Alignment" score > 8.

---
*Authored by Jules (Intelligence Architect)*
