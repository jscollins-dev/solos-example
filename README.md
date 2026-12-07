# solos-example

A made-up SOLOS space for a small bakery: the shape of a space, and a place to try the `solos` command. The bakery's
owner is `sam`; `claude@laptop` and `helper@server` are the agents (`executors.json` says what each may claim).

```
space.json          the space: name, job prefix (B), owner, areas, the core version it pins
executors.json      who may claim jobs in which areas
allowed_signers     the agents' commit signing keys (empty here)
AGENTS.md, rules/   what agents read before working (solos context prints it with the job)
areas/<area>/       README.md for the area, jobs/ for its jobs, pipelines/ for repeatable work
config-example/     a matching solos-config, so the walk-through below runs on your machine
```

## Walk-through

You need Node 22 or later and git. Clone the `solos` core and this repo next to each other:

```sh
git clone https://github.com/jscollins-dev/solos.git ~/solos/core
git clone https://github.com/jscollins-dev/solos-example.git ~/solos/example
alias solos="node ~/solos/core/cli/solos.mjs"
```

A claim counts only once it is pushed, so the space needs a remote you can push to. Make a local one standing in for
GitHub, then set the machine up as the agent `claude@laptop`:

```sh
cd ~/solos/example
git init -q --bare ~/solos/bakery.git
git remote set-url origin ~/solos/bakery.git && git push -q -u origin main
solos setup --config ~/solos/example/config-example --executor claude@laptop
solos doctor
```

Work a job as the agent:

```sh
solos jobs --open
solos start B2                         # claims it: a pushed commit
solos context B2                       # the job, the space's rules, the area's notes
solos checkpoint B2 "Called the service company; two dates offered"
solos ask B2 "Tuesday the 9th or Thursday the 11th?"
```

The job now waits on `sam`. Answer as the owner (`SOLOS_EXECUTOR` switches who you are), then carry on as the agent:

```sh
SOLOS_EXECUTOR=sam@laptop solos inbox
SOLOS_EXECUTOR=sam@laptop solos job answer B2 "Thursday" --no-start
solos resume B2
solos checkpoint B2 "Booked for Thursday the 11th"
solos job done B2 "Oven service booked for Thursday the 11th"
git log --format='%s%n%b' -3                # one commit per event, with trailers
```

Plan work with dependencies, and a pipeline (`areas/marketing/pipelines/newsletter/`):

```sh
SOLOS_EXECUTOR=sam@laptop solos job edit B1 --pipeline newsletter
SOLOS_EXECUTOR=sam@laptop solos job plan B1        # one child job per step, wired together
solos jobs --ready                                  # only the step that can start now
```

To see two agents race for the same job, run `bash demo/race.sh` in the core.

## License

MIT
