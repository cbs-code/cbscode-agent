# agent/plugin/

The guard that runs inside the engine. Every tool call of a lane passes it before it runs, is decided by the policy on
the machine, and fails closed when no decision can be had. It also removes secrets from the environment of the
shells lanes start.

Source: arrives with the first open-source release.
