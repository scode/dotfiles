This is for running builds, tests and other commands on boats. To run an agent on one, use `scode-ssh-delegate` instead.

First look for the repository's own boat instructions, including in files its `AGENTS.md` does not mention, such as
those under `.agents/`. If there are any, follow those instead of this file.

Otherwise run `kd boatpool instructions` and follow its output. The number the user gave is the pool's budget. If they
gave none, ask for one.

If `kd` does not know `boatpool`, say so and suggest `kd cargo scode update`. If `kd` is not installed, say so and point
to https://github.com/scode/kd. In both cases continue without boats, and do not drive the `boat` CLI yourself instead.
