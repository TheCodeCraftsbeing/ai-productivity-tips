# Performance prompts

Reusable prompts for getting coding agents to make code genuinely faster.

## Fix root causes (from Lauren, @poteto)

> Do the hard, right thing. Reject workarounds, embrace the pain, and fix root causes. Caching, timeouts, limits, caps are a crutch until the code is fast.

## Push to hardware limits (from Lauren, @poteto)

> Push to the limits of physics. On hot paths and scale, never accept the first working result. Compute hardware limits in bandwidth, cycles, cores, or frame time, iterate hard until near them, and keep only measured gains. Leave cold bugfixes simple.

Source: https://x.com/poteto/status/2139142978375463208

## Trim the hot path (from Addy Osmani, @addyosmani)

> Find all the work on the hot path. Get a list of who consumes the results. Remove work that no one consumes. Move work that only needs to run once out of the loop. Defer work that no one is waiting for. Then optimize what remains.

Source: https://x.com/addyosmani/status/2139258297308127436
