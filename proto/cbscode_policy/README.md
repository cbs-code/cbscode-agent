# proto/cbscode_policy/

The policy engine: it classifies every tool call of a lane into a tier (T0 to T4) with a fixed rule set, and decides,
together with the organization's preset and the machine's own policy file, whether the call runs, is denied or waits
for an approval.

Source: arrives with the first open-source release.
