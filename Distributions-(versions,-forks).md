Since main-line development is stalled until 1.0 ([#150](/sstephenson/bats/issues/150)), forks are bound to solve various issues in their own way. 
Also note `Road to v1.0` [#196](/sstephenson/bats/issues/196)

## Bash Forks

### [bats-mpe](/bvberkum/bats)<sup>[Broken link]</sup>

- Easier test-diagnostic output.
- Selective test execution (iow. skip unselected tests).
- Added TODO state for test (in addition to passed/failed/skipped).

Also started [CI test setup](https://travis-ci.org/bvberkum/bats), and made some flexible [Alpine](https://hub.docker.com/r/bvberkum/alpine-bats) and [Debian](https://hub.docker.com/r/bvberkum/debian-bats) docker images for testing anything with BATS.

## Fish Shell

### [fishtape](/fisherman/fishtape)

- Clone/port for Fish users [#133](/sstephenson/bats/issues/133)