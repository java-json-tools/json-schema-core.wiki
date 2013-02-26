## Notes

Ideas thrown in the wild.

## For 1.2.x

### Combining outputs into a new input

Right now, this is done by hand. Scenario:

* processor `p1` has output `O1`;
* processor `p2` has output `O2`;
* processor `p` has an input consisting of a combination of `O1` and `O2`.

Find a generic way to allow such combinations. Find a generic way to "wait for" `p1` and `p2` before invoking `p`.

### Customize error reportings in processing chains

`.failOnError()` does the job but it is crude. Allow to customize its behaviour somewhat. Message template?
