# @PovilasKorop

- [#2] Turn telemetry off in coding agents. He quotes a report that Google's Antigravity sent developers' .env secrets to Google's analytics servers in plaintext, along with prompts, files the agent read, code diffs, and terminal output, and that switching telemetry off stopped it.
  - Post: https://x.com/PovilasKorop/status/2139299918258839583
  - Links: https://x.com/sysxplore/status/2139252793802203573
- [#3] Laravel tip: never trust `?per_page=` from the request, because someone can send `per_page=1000000` and load the whole table. Cap it with `min($request->integer('per_page', 15), 100)`.
  - Post: https://x.com/PovilasKorop/status/2139312052883562711
- [#4] Laravel Rust tip: mark the login handler with `#[laravel::auth::page(login)]` so guests are redirected there. The URL can be anything, and there is no route name to remember.
  - Post: https://x.com/PovilasKorop/status/2139339229960319041
- [#5] Don't ask which LLM to use for coding. Ask which LLM to use when, and for what type of task, because all models have strengths. His example: Astra is best at code review.
  - Post: https://x.com/PovilasKorop/status/2139363092857278505
