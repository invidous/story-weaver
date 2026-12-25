# Model catalog policy

## December 25, 2026 refresh

Checked against official provider documentation on December 25, 2026. Defaults (Sonnet 5.5, Gemini 3.8 Flash, GPT-6.1 Sol), the archive models, and every saved selection that is still valid are unchanged.

| Provider | Change | Old | New | Notes |
| --- | --- | --- | --- | --- |
| Anthropic | Added | | `claude-sonnet-5-6` | Released Dec 21. $2 / $10 per 1M. Default effort is `medium`, not Sonnet 5.5's `high`. Thinking cannot be turned off; the app never sends a `thinking` setting. |
| Anthropic | Added | | `claude-opus-5-6` | Released Dec 21. $4 / $20. Requires 30-day data retention, so organizations without it get a 400 error from the API. |
| Anthropic | Added | | `claude-fable-5-2` | Released Nov 9. $8 / $40, cheaper than Fable 5.1 ($10 / $50). |
| Google | Migrated | `gemini-4-argon` | `gemini-4-carbon` | Argon is deprecated; since Dec 15 Google routes it to Carbon at the same $4 / $20. |
| Google | Migrated | `gemini-2.5-pro` | `gemini-3.8-flash` | Shut down Dec 1; Google routes the endpoint to 3.8 Flash. |
| Google | Migrated | `gemini-2.5-flash` | `gemini-3.5-flash-lite` | Shut down Dec 1; Google routes the endpoint to 3.5 Flash-Lite. |
| Google | Added | | `gemini-4-carbon` | Stable flagship reasoning, $4 / $20. Ignores `temperature`. Google advises a limit of at least 32,768 output tokens, so that is the floor. No explicit caching (the app never uses it). |
| Google | Added | | `gemini-helium` | Stable, released Dec 18, $1.50 / $7.50. Google's recommended general-purpose model; it succeeds Gemini 4 Hydrogen. Output floor 65,536, as Google advises. |
| Google | Added | | `gemini-4-neon` | Stable, $3 / $15. Faster frontier reasoning. Output floor 65,536. |
| OpenAI | Added | | `gpt-6.3-astra`, `gpt-6.2-astra` | $8 / $40, Chat Completions supported. Sent with `low` reasoning and a 32,768-token floor like the other GPT-6 reasoning models. |
| OpenAI | Added | | `gpt-6.2-sol` | $2 / $10, Chat Completions supported. **Assumption:** it takes the same settings as GPT-6.1 Sol (medium reasoning, 32,768 floor, section 6A and the voice exemplar), because it fills the same role. Nothing has been observed on it yet. Remove `calibration:'develop'` if it narrates well without it. |

Labels now show current prices. Gemini 3.8 Flash and 3.6 Flash double on Jan 1, 2027 ($0.75 / $3.75 becomes $1.50 / $7.50), and Gemini 4 cache writes cost 1.25x from Jan 12, 2027 (the app does not write explicit caches).

Not added: Claude Mythos (limited availability); Gemini 4 Hydrogen (superseded by Helium at the same price); the OpenAI cyber, law, healthcare, and life-sciences variants; and image, audio, realtime, and embedding models. `gemini-2.5-flash-lite` stays out because Google limits it to previous users. No entry in the catalog is deprecated by its provider.

Not verifiable from documentation, so the first live turn on each is the test:
- **Gemini 4 request shape.** Google's pages for Carbon, Helium, and Neon show only Interactions API examples. The Helium and Neon pages say they work "across both" `generateContent` and the Interactions API; the Carbon page does not say. The app sends `streamGenerateContent`, and no page states that it is supported.
- **Gemini thought signatures.** Google says client-managed `generateContent` histories should return prior model turns and thought signatures unchanged. The app stores only plain text, so it cannot. The effect on Gemini 4 quality is unknown.
- **Claude API version.** The app still sends `anthropic-version: 2023-06-01` and omits sampling parameters from every Claude 5.x request. Version `2026-10-21` rejects `temperature`, `top_p`, and `top_k` even at default values, which only matters if the version is changed. Haiku 4.5 is the one Claude entry that still gets `temperature`. Anthropic's pages do not say whether `2023-06-01` stays supported.
- **Account access** to any model, and storytelling quality.

Sources: [Claude models](https://platform.claude.com/docs/en/models/overview), [Claude deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations), [Claude pricing](https://platform.claude.com/docs/en/about-claude/pricing), [Claude Sonnet 5.6](https://platform.claude.com/docs/en/models/sonnet-5-6/overview), [Claude Opus 5.6](https://platform.claude.com/docs/en/models/opus-5-6/overview), [Claude Fable 5.2](https://platform.claude.com/docs/en/models/fable-5-2/overview), [API version 2026-10-21](https://platform.claude.com/docs/en/api/migration-2026-10-21), [OpenAI models](https://developers.openai.com/api/docs/models), [OpenAI deprecations](https://developers.openai.com/api/docs/deprecations), [OpenAI pricing](https://developers.openai.com/api/docs/pricing), [GPT-6.3 Astra](https://developers.openai.com/api/docs/models/gpt-6.3-astra), [GPT-6.2 Sol](https://developers.openai.com/api/docs/models/gpt-6.2-sol), [Gemini models](https://ai.google.dev/gemini-api/docs/models), [Gemini deprecations](https://ai.google.dev/gemini-api/docs/deprecations), [Gemini pricing](https://ai.google.dev/gemini-api/docs/pricing), [Gemini latest models](https://ai.google.dev/gemini-api/docs/latest-model).

## Narrator voice routing (November 11, 2026)

Catalog entries marked `calibration:'develop'` (`gpt-6.1-sol`, `gpt-6-luna`, `gpt-5.6-luna`) get section 6A and a short voice exemplar (`VOICE_EXEMPLAR` in `js/models.js`, about 270 words) in the HOST MODEL CONTEXT note at the end of each request. The exemplar is uncached and adds roughly 350 tokens per turn. It is campaign-neutral on purpose, and must stay free of the framework's banned vocabulary. Mark a model only after observing flat, procedural narration from it. Claude and Gemini are unmarked: Gemini already writes with a strong voice, and 6A's development guidance would add length to a model that over-narrates.

## GPT-6.1 Sol reasoning (November 10, 2026)

`gpt-6.1-sol` now sends `reasoning_effort: medium` instead of `low`, as a single-variable test. Sol campaigns kept narration procedurally safe even after the pacing consolidation, and low effort on a roughly 70K-token rulebook may favor its most cautious rules. Reasoning tokens count toward `max_completion_tokens`, so Sol gets a 32,768-token output floor, like Claude 5.x. That is a ceiling, not a target length. Expect higher per-turn cost from the extra reasoning tokens (output rate, $10 per 1M). This applies to Sol's archive summaries too. Revert to `low` if the play comparison shows no gain.

## Calibration routing (November 9, 2026)

Meaningful-beats pacing is now the framework default for every model, so `gpt-6.1-sol` no longer needs the `'beats'` flag. Only `calibration:'luna'` (`gpt-6-luna`, `gpt-5.6-luna`) remains. It enables the Luna-only narrative-depth section 6A through the HOST MODEL CONTEXT note.

## Calibration routing (November 7, 2026)

The framework's `[MEANINGFUL-BEATS]` profile (formerly `[LUNA-BEATS]`) is routed by the catalog's `calibration` field:

- **`'luna'`** (`gpt-6-luna`, `gpt-5.6-luna`): the whole profile, including the Luna-only narrative-depth section 6A.
- **`'beats'`** (`gpt-6.1-sol`): the profile without 6A. Added after a Sol campaign repeatedly turned GM-owned facts into player questions and looped on settled evidence.
- **Unmarked**: default pacing.

Every narrative request names the active model and its scope in a HOST MODEL CONTEXT note, so switching models changes the profile on the next turn. Mark a model only after observing the behavior the profile corrects on that model; never infer it from a family name or alias.

## October 30, 2026 refresh

Checked against official provider documentation on October 30, 2026. Defaults, saved selections, and the Luna-only calibration are unchanged.

| Change | Old | New | Reason |
| --- | --- | --- | --- |
| Added | — | `gpt-6.1-terra` | Listed with the GPT-6 lineup. $1 / $5 per 1M; prompts over 272K input tokens cost 2x input and 1.5x output. Chat Completions supported; sent with `low` reasoning like the other GPT-6 entries, without `temperature`. Not a Luna model. |
| Output floor | 12,288 (8,192 for archives) | at least 32,768 for Claude 5.x | Thinking is on by default and counts toward `max_tokens`. Anthropic says to leave room for thinking plus the reply, and to set a large limit at the `high` default used by Sonnet 5.5 and Fable 5.1. The floor is a ceiling, not a target length; billing is for tokens produced. |
| Token estimate | ~4 characters per token for every model | ~2.5 for Claude 5.x | Anthropic documents about 2.5M characters per 1M tokens on the current tokenizer, so the Desk estimate was low by roughly 60% for these models. Other models keep the rough 4-character estimate, which no provider documents. The estimate now names the model and updates when Settings changes it. |

Re-verified with no change needed: every existing OpenAI entry, including `chat-latest`, is listed without a deprecated badge. The Gemini 3.7/3.5 Flash routing, the Gemini 3.1 Flash-Lite date, Argon's handling (no `temperature`, no explicit cache, 32,768 output floor within its 65,536 synchronous default), and the Claude lifecycle all match the October 18 notes. The app sends no Gemini thinking level, so 3.8 Flash's unsupported `minimal` setting cannot be sent. It also stays on Anthropic API version `2023-06-01`, and sends `temperature` only to Haiku 4.5, which accepts it there; the slider's 1.0 maximum is within that model's range.

Verification was static, with mocked providers. No live calls were made, so account access is not confirmed.

Sources: [OpenAI models](https://developers.openai.com/api/docs/models), [OpenAI all models](https://developers.openai.com/api/docs/models/all), [GPT-6.1 Terra](https://developers.openai.com/api/docs/models/gpt-6.1-terra), [Claude models](https://platform.claude.com/docs/en/models/overview), [Claude effort and max_tokens](https://platform.claude.com/docs/en/build-with-claude/effort), [Claude deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations), [Gemini models](https://ai.google.dev/gemini-api/docs/models), [Gemini deprecations](https://ai.google.dev/gemini-api/docs/deprecations).

## October 18, 2026 refresh

Checked against official provider documentation on October 18, 2026. Defaults are unchanged: Sonnet 5.5, Gemini 3.8 Flash, and GPT-6.1 Sol. Saved choices that remain in the catalog are kept as they are.

| Change | Old | New | Reason |
| --- | --- | --- | --- |
| Added | — | `claude-haiku-5-5` | Released October 7, 2026. $0.10 / $0.50 per 1M for prompts up to 100K tokens, $0.50 / $2.50 above that. Rejects `temperature`, so it is sent without one. |
| Anthropic Quick archive | `claude-haiku-4-5-20251001` | `claude-haiku-5-5` | Haiku 4.5 ($1 / $5) has a tentative retirement date of "not sooner than October 15, 2026". Haiku 5.5 is cheaper at either prompt size. Haiku 4.5 stays selectable. |
| Added | — | `gemini-4-argon` | Stable flagship reasoning model. $2 / $10 through November 30, 2026, then $4 / $20. Google says `temperature` is ignored, so it is omitted. Output is raised to at least 32,768 tokens because thinking uses part of the limit. |
| Removed, migrated | `gemini-3.7-flash` | `gemini-3.8-flash` | Google routes the old endpoint to 3.8 Flash. |
| Removed, migrated | `gemini-3.5-flash` | `gemini-3.6-flash` | Google routes the old endpoint to 3.6 Flash. |
| Label | `gemini-3.1-flash-lite` | same | Shuts down May 7, 2027; Google's replacement is `gemini-3.5-flash-lite`. |
| Label | `gpt-6-astra`, `chat-latest`, `claude-fable-5-1` | same | Added verified prices: $10 / $50, $5 / $30, $10 / $50. |

A saved selection of a removed Gemini ID resolves to Google's named replacement, not the generic default. Settings explains the change, and the stored value is untouched until the player saves. Unknown IDs still fall back to the provider default.

Unchanged after checking: Gemini 3.1 Pro Preview (no shutdown announced; still the Google Deep archive model), Gemini 2.5 (existing users only), and the OpenAI GPT-5.x entries (not listed as deprecated). Gemini 4 Argon would be a stronger Deep archive choice, but it costs twice as much from December 1, so it is offered rather than made the default.

Verification was static. Model pages, deprecation tables, and pricing were checked, and request bodies were inspected with mocked providers. No live provider calls were made, so account access and storytelling quality remain untested.

Official sources: [Claude models](https://platform.claude.com/docs/en/models/overview), [Claude Haiku 5.5](https://platform.claude.com/docs/en/models/haiku-5-5/overview), [Claude deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations), [Claude pricing](https://platform.claude.com/docs/en/about-claude/pricing), [Gemini models](https://ai.google.dev/gemini-api/docs/models), [Gemini 4 Argon](https://ai.google.dev/gemini-api/docs/models/gemini-4-argon), [Gemini migration notes](https://ai.google.dev/gemini-api/docs/latest-model), [Gemini deprecations](https://ai.google.dev/gemini-api/docs/deprecations), [Gemini pricing](https://ai.google.dev/gemini-api/docs/pricing), [OpenAI models](https://developers.openai.com/api/docs/models), [GPT-6 Astra](https://developers.openai.com/api/docs/models/gpt-6-astra), [chat-latest](https://developers.openai.com/api/docs/models/chat-latest), [OpenAI deprecations](https://developers.openai.com/api/docs/deprecations).

### Luna calibration routing (October 20, 2026)

Catalog entries marked `calibration:'luna'` (`gpt-6-luna`, `gpt-5.6-luna`) receive the framework's Luna-only `[LUNA-BEATS]` profile. Every narrative request carries a HOST MODEL CONTEXT note naming the active model and whether the profile applies, so switching to any other model turns it off. Mark future Luna releases only after the provider names them Luna; never infer it from an alias such as `gpt-5.5`.

## September 29, 2026 refresh

The current menu adds Claude Sonnet 5.5 (`claude-sonnet-5-5`), Claude Opus 5.5 (`claude-opus-5-5`), GPT-6.1 Sol (`gpt-6.1-sol`), GPT-6 Luna (`gpt-6-luna`), and the missing Gemini 3.6 Flash fallback. Gemini 3.8 Flash remains Google's current general text default. Gemini 2.5 entries are marked for existing users only, per Google's access notice. Older saved choices remain selectable; the update does not overwrite browser settings or keys.

Fresh/default selections: Sonnet 5.5 for Anthropic, GPT-6.1 Sol for OpenAI, Gemini 3.8 Flash for Google. Existing saved selections take precedence. Archive Deep now uses Opus 5.5 or GPT-6.1 Sol; OpenAI Quick uses GPT-6 Luna. Google's archive models and Anthropic Quick remain unchanged.

The new OpenAI choices use low reasoning and omit sampling controls through the existing Chat Completions adapter. Both support this app's text-only use of that endpoint. Sonnet 5.5 omits temperature because non-default sampling is rejected. No live provider requests were made for this refresh; account availability and prose quality are not established by the offline checks.

### Storytelling and cost

Start by auditioning Sonnet 5.5 for quality-first storytelling and GPT-6 Luna for a strict budget; Gemini 3.8 Flash is a middle-cost candidate. GPT-6.1 Sol is another candidate at Sonnet's base token price. This is a selection hypothesis, not a measured ranking of fiction quality. Compare the same campaign branch and a few ordinary, tense, and emotionally nuanced scenes; check distinct voices, agency, continuity, and caricature, not just elegant prose.

Standard uncached text rates per million tokens, checked September 29:

| Model | Input | Output | Illustration: 77K input + 1K output |
| --- | ---: | ---: | ---: |
| Claude Sonnet 5.5 | $2 | $10 | $0.164 |
| GPT-6.1 Sol | $2 | $10 | $0.164 |
| Gemini 3.8 Flash | $0.75 | $3.75 | $0.0615 |
| GPT-6 Luna | $0.10 | $0.50 | $0.0082 |

Illustrations exclude caching, cache-write charges, extra reasoning tokens, taxes, and other services; the app's character-based estimate is not a provider token count. Gemini's quoted introductory pricing expires December 31, 2026. Archive & Trim reduces history, but the full framework still goes into every narrative request. The client does not explicitly request Anthropic prompt caching; cached discounts should not be assumed in budget estimates.

Official sources: [Claude models and rates](https://platform.claude.com/docs/en/models/overview), [Sonnet 5.5 compatibility](https://platform.claude.com/docs/en/models/sonnet-5-5/overview), [GPT-6.1 Sol](https://developers.openai.com/api/docs/models/gpt-6.1-sol), [GPT-6 Luna](https://developers.openai.com/api/docs/models/gpt-6-luna), [OpenAI pricing](https://developers.openai.com/api/docs/pricing), [Google model catalog](https://ai.google.dev/gemini-api/docs/models), [Gemini 3.8 announcement and introductory pricing](https://blog.google/innovation-and-ai/models-and-research/gemini-models/3-8-flash-and-3-8-flash-cyber/).

## Archived September 6 catalog notes

The catalog in `js/models.js` was checked on 2026-09-06 against provider documentation. Model access and retirement are account/provider dependent; the picker keeps older choices as fallbacks and migrates an unknown saved ID to the provider default.

- Anthropic: `claude-fable-5-1`, `claude-opus-5`, `claude-sonnet-5`, `claude-haiku-4-5-20251001`. Current Sonnet 5 rejects non-default sampling parameters, so the client omits temperature for that model.
- Google: `gemini-3.8-flash`, `gemini-3.7-flash`, `gemini-3.5-flash`, `gemini-3.5-flash-lite`, `gemini-3.1-pro-preview`, `gemini-3.1-flash-lite`, and 2.5 fallbacks.
- OpenAI: `gpt-6-astra`, `gpt-5.6-sol`, `gpt-5.6-luna`, `chat-latest`, `gpt-5.5`, and `gpt-5.4-mini`. GPT-6 Astra requires unsupported sampling parameters such as temperature to be omitted; this client continues to use Chat Completions for text generation.

The official references used for this release are [OpenAI model guidance](https://developers.openai.com/api/docs/guides/latest-model), [Claude models overview](https://platform.claude.com/docs/en/models/overview), [Claude Sonnet 5 details](https://platform.claude.com/docs/en/models/sonnet-5/overview), and [Google Gemini models](https://ai.google.dev/gemini-api/docs/models).

This is a small browser application. If a provider rejects a model because it is unavailable to your account, choose another catalog entry in Settings; existing browser keys are unchanged by model migration.
