## Notes

Ideas thrown in the wild. Not necessarily in order.

## For 1.2.x

### JSON Patch support (in progress)

Obvious.

### Better exception messages when passed a `ProcessingMessage`

There are, after all, a lot of informations in there which can be useful to report. Right now, only the message is reported and this is rather poor.

### ValuePair

Can have its uses. Interface still to be defined however.

### Path redirects

Right now, only schema redirects exist. Also implement path redirects.

### Make schema loading use processors

Right now, all the logic is "hardcoded" within `SchemaLoader`. Split into different processors. Particularly beneficial for URI rework before loading.

## Future plans

Some of these may, or may not, make it in 1.2.x.

### Write examples

Not easy to think of "useful" examples for such a generic library...

### Combining outputs into a new input

Right now, this is done by hand. Scenario:

* processor `p1` has output `O1`;
* processor `p2` has output `O2`;
* processor `p` has an input consisting of a combination of `O1` and `O2`.

Find a generic way to allow such combinations. Find a generic way to "wait for" `p1` and `p2` before invoking `p`.
