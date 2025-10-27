# gsap.matchMediaRefresh()

Immediately reverts all active/matching [MatchMedia](/docs/v3/GSAP/gsap.matchMedia\(\).md) objects and then runs any that currently match. This can be particularly useful when you need to accommodate a UI checkbox that toggles something like "reduce motion":

## Demo[​](#demo "Direct link to Demo")

#### loading...

[GSAP Basic Tween](https://codepen.io/GreenSock/embed/RwMQwpR?default-tab=result\&theme-id=41164)

note

Note that it does **not** destroy any gsap.matchMedia() instances. It simply reverts any currently matching ones, and then re-runs any that match. Think of it almost like what would happen if you completely resized the window in such a way that all currently matching ones no longer matched, and then the window got resized back to the original size so that they match again.
