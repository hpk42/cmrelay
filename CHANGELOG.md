
## [0.7.0] - 2026-12-08, chatmail/relay 1.14.0

### CI

- use released cmlxc and its incus action.
- upload local PR artifacts to github.
- use merl1's artifact store to pass built installers between jobs.

### Features / Changes

- add postqueue, postsuper, postcat and mailq commands.
- a new "cmrelay --version" now prints own and chatmail/relay version.
- name the commit of a dev build in its version.

### Miscellaneous Tasks

- various cleanups for release process and docs.
- one line and indirection less.
- bump version.
- update to chatmail/relay 824b5ec44400bea2b49b49ee1ae4613ba585dcab.
- update to relay 1.14.0 (e53a1b0af24efc227c7c9eccf9fd34c148713141).


## [0.6.0] - 2026-11-23

### Features / Changes

- installer: verify-cmrelay-signature checks install files signatures.

### Fixes

- status: count a unit restarting in a loop as not running.
- make sure unbound is restarted after hand back.
- prechecks: refuse a deploy while another service uses port 53.
- bump nixpkgs 26.05 to 2026-11-21.

### Miscellaneous Tasks

- also use the cache for releases for now.
- installer: chore-bump-nixpkgs lists the packages whose versions changed.
- improve chore-sync-from-relay to highlight doc changes.
- update to chatmail/relay 8a7dcba595b397473b6db7637876f1b79fd22bb5.

### Other

- simplify getting started and create a dedicated takeover page.

### Tests

- installer: run chatmail/relay cmdeploy tests in the full cmlxc round.


## [0.5.0] - 2026-11-21

initial signed release of cmrelay, the single-file chatmail relay installer
