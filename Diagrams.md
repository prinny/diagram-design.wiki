# Diagrams and animations

Generated with the skill itself from `~/sandbox/draftpaper` data, then rendered headless and validated (`self_check` + `verify_geometry` both exit 0).

![Fork workflow architecture](architecture.png)

![Process lifecycle](process.png)

![Swimlane board flow](swimlane.png)

![PR lifecycle state machine](state-machine.png)

## Animation

The shipped `example-policy-trace-animated.html` proves the `reveal` controller (one autoplay, ends complete, `prefers-reduced-motion` shows the static frame). Screenshot:

![Animated policy trace](animated-policy-trace.png)

Full HTML: `architecture.html`, `process.html`, `swimlane.html`, `state-machine.html`, `animated-policy-trace.html` in this wiki repo. Backend: issue #1, discussion #2, PRs #3/#521.
