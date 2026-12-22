# PostHog AI Observability report

> ⚠️ **Needs your attention**
> - Status: **wired, unverified**. Run one agent turn and check **AI Observability > Traces** in PostHog.
> - Install the new dependency (`posthog`) in your environment, e.g. `pip install -e .`. I did not run the package manager. LiteLLM must be 1.77.3 or newer for the PostHog callback; its version is unchanged.

## Variant

`litellm`. SWE-agent makes every model call through `litellm.completion` in `sweagent/agent/models.py` (`LiteLLMModel`). No other LLM SDK is used.

## Changes

- `pyproject.toml`: added `posthog` to `dependencies`. All existing dependencies are untouched.
- `sweagent/agent/models.py`, in `LiteLLMModel`:
  - When `POSTHOG_API_KEY` is set, it creates a `Posthog` client and adds `"posthog"` to `litellm.success_callback` and `litellm.failure_callback`. If the key is missing, it emits a warning and keeps running. The client flushes through `atexit`.
  - It passes `metadata={"$ai_session_id", "$ai_trace_id"}` to `litellm.completion`.
  - New `set_posthog_context()` and `capture_tool_span()` methods. The second sends an `$ai_span` event.
- `sweagent/agent/agents.py`, in `DefaultAgent`:
  - `setup()` creates one session id per agent run, `<instance id>-<8 hex chars>`, with characters outside PostHog's allowed set replaced.
  - `step()` creates a new trace id for each step. Every model call in that step, including requeries and retries, shares it.
  - `handle_action()` captures each executed action (the tool run) as an `$ai_span` event in the step's trace.
- `.env`: `POSTHOG_API_KEY` and `POSTHOG_API_URL` (git-ignored). `.env.example` documents both names with empty values. SWE-agent's existing `.env` loader picks them up.
- `.posthog-wizard-cache/.posthog-ai.json`: run record.
- `posthog.json` and `AGENTS.md`: record the PostHog project (802302) for hog.

## What to expect in PostHog

- **Session:** one agent run on one instance.
- **Trace:** one agent step. It holds the `$ai_generation` event(s) and an `$ai_span` named after the tool function, or the first word of the command.
- **Person:** anonymous. SWE-agent has no user id, so I did not invent one. Generations get LiteLLM's default distinct id. Spans use the session id with `$process_person_profile: false`.
- **Not instrumented:** the model calls made by the reviewer and action sampler (`reviewer.py`, `action_sampler.py`). They have no step context, so their generations arrive as separate traces without a session id. I did not add tracing for them. The benchmark and eval tooling was also left alone.
- **Exception autocapture:** not enabled, because AI Observability setup does not add error tracking.

## How to trigger one turn

Run any normal agent run, e.g. `sweagent run --agent.model.name=<model> --problem_statement.github_url=<issue url>`. Each step produces one trace. Then open **AI Observability > Traces** and open the newest trace. Check that the steps of the run share one session, and that each trace has a generation and an `$ai_span`.

## Privacy mode

- **Setting:** privacy mode is off. The LiteLLM callback sends `$ai_input` and `$ai_output_choices`, so prompts and completions are captured. Spans also carry the executed command and its output. No `privacy_mode` option exists in this setup, and there is no existing privacy setting in the project.
- **When to change it:** before sending prompts or responses whose sensitive content must not be stored in PostHog, such as proprietary repository code.
- **How:** the LiteLLM callback has no `privacy_mode` flag. Per LiteLLM's docs, add `"no-log": True` to the `metadata` in `LiteLLMModel._single_query` (`sweagent/agent/models.py`) to skip logging for requests. For spans, remove or edit the `$ai_input_state` / `$ai_output_state` properties in `capture_tool_span`.
- **What it changes:** it stops the content of the requests you exclude from being sent. It does not remove events already stored.
- Docs: [AI Observability privacy mode](https://posthog.com/docs/ai-observability/privacy-mode).
