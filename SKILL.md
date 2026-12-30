---
name: blood-instructor
description: Structured LLM extraction in Blood — define an instructor.Schema, call instructor.extract / extract_typed with a Model layer (Http for OpenAI-compatible, Anthropic or Gemini endpoints, Fake for tests), and let validation-feedback retries fix bad replies. Use when a Blood program needs typed JSON out of an LLM.
---

# blood-instructor

Package `instructor` (repo `Zul-Qarnain/blood-instructor`), pinned to
Blood 0.0.28. Blood is pre-alpha; its TLS is unaudited — no production
secrets.

## Install

```sh
blood pkg add github:Zul-Qarnain/blood-instructor@v0.4.1 --name instructor  # paste caps/grants lines, then:
blood pkg lock
```

## Core pattern

```blood
let schema = instructor.Schema.object([
    instructor.Field.req("name", instructor.Schema.string().length(1, 80)),
    instructor.Field.req("qty", instructor.Schema.integer().range(1.0, 100.0)),
    instructor.Field.opt("note", instructor.Schema.optional(instructor.Schema.string())),
])
let config = instructor.Config.openai("gpt-4o-mini", key_from_secret_store)
provide { http.Client.Host, instructor.Model.Http(config.clone()) } {
    let outcome = instructor.extract(schema, "order", prompt, config)?
    // outcome.value: std.json.Value, outcome.text, outcome.attempts
}
```

- Typed struct instead: `@derive(std.Json) struct Order { ... }`, then
  `instructor.extract_typed<Order>(schema, "order", prompt, config)?`.
- `extract` needs `{ instructor.Model }` and fails `{ instructor.Error }`
  (`Transport` / `Http { status, body }` / `BadResponse` /
  `Validation { issues, attempts, last_text }` / `Schema` (broken
  schema, before any model call) / `Budget` / `Incomplete`).
  `outcome` carries `value`, `text`, `attempts`, cumulative `usage`,
  `finish_reason`. `extract_list`/`extract_list_typed<T>` for lists; `extract_many` (sequential, `Vec<Result<Outcome, Error>>`); `extract_image(schema, name, prompt, image_url_or_data_uri, config)` for multimodal.
- Schema builders: `string/integer/number/boolean/enumeration([...])/
  array(s)/object([Field.req/Field.opt])/optional(s)/union([...])`
  (any branch; defaults from first fitting branch) `/map(value_schema)`
  (arbitrary string keys; `.length` bounds entries; map is NOT
  OpenAI-strict/Anthropic-strict compatible — use Tools/JsonObject/
  MdJson mode there), presets
  `email()/url()/date()/uuid()/slug()/semver()`, refined with `.describe`, `.range`, `.pattern`,
  `.length` (characters), `.check_str(fn)` where `fn` is a plain named
  `fn(str) -> Option<str>` (`.Some(msg)` rejects; stored functions
  cannot capture). Defaults: `.default_str/.default_int/.default_bool/
  .default_json` fill missing fields; `outcome.text` has defaults
  applied. Optional fields are sent required-but-nullable for strict
  structured-output mode; missing or null both validate.
- Unknown object fields are validation errors. All issues are collected
  and fed back to the model each retry; `max_retries` counts retries
  after the first attempt.
- `Config.provider`: `.OpenAiCompat` (default), `.Anthropic`,
  `.Gemini`; presets `Config.openai/groq/openrouter/together/
  deepseek/mistral/xai/fireworks/cerebras/sambanova/deepinfra/
  perplexity/anthropic/gemini(model, key)`. `Model.Http(config)`
  dispatches on provider (`Model.OpenAi` legacy alias, same
  behaviour); pass the same config to layer (`config.clone()`) and
  `extract`. `Config.headers: Vec<Header>` extra headers after auth.
  Anthropic: forced strict tool in JsonSchema/Tools mode (strict
  dropped with map schemas, non-object roots wrapped in
  `{"value":...}`), `max_tokens` defaults 4096, version pinned
  2023-06-01; newest models may 400 on forced tool_choice — use
  `.JsonObject`. Gemini: `responseJsonSchema` except MdJson,
  unsupported keywords stripped (`gemini_schema_json`), local
  validation still enforces them. Truncation → `Error.Incomplete`,
  refusal/safety → `Error.BadResponse`, HTTP error body preserved
  in `Error.Http`. No live endpoint tested with a real key yet.
- `Config.mode`: `.JsonSchema` (default), `.Tools` (forced tool call),
  `.JsonObject`, `.MdJson`. `Config.token_budget`, `retry`
  (transport backoff), `on_event` hook, `context` for
  `.check_value(fn)` cross-field rules. Custom `Model` layers return
  `instructor.Completion` (`Completion.text_only(text)` shortcut);
  `Model.FakeFull` scripts usage/finish reasons in tests.
  `Config.temperature`/`max_tokens` are `Option`s (`.None` = endpoint
  default); `Config.system_prompt` appends extra instructions.
  Code fences/prose around the JSON reply are stripped automatically.
  `Model.Cached(capacity)` LRU decorator (provide right of the real
  transport; `CacheCtrl.stats()/clear()`); `Message.images`
  (URLs or data URIs) for multimodal messages.
  `Config.base_url` accepts any OpenAI-compatible HTTPS endpoint
  (plain `http://` is rejected by `pkg/http`, so local Ollama needs an
  HTTPS proxy); empty `api_key` sends no auth header.

## Tests

No network, no key: provide the fake and script the replies.

```blood
provide { instructor.Model.Fake(["{\"qty\":0}", "{\"qty\":2}"]) } {
    let outcome = instructor.extract(schema, "order", "hi", instructor.Config { model: "fake" })?
    assert outcome.attempts == 2
    assert instructor.FakeCtrl.calls() == 2
    assert instructor.FakeCtrl.prompts()[1].contains("$.qty")
}
```

Validator alone: `instructor.validate(schema, value)` /
`instructor.validate_text(schema, text)` return `Vec<instructor.Issue>`
(empty = fits); `instructor.issues_text(issues)` renders them for a prompt.
