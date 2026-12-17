# agent/engine/

The engine is the container image the lanes run in. This folder will hold its recipe (the Dockerfile and its pinned
inputs: base image by digest, wheels by hash, and the provider clients by the checksums their publishers give) and the
code the agent uses to render the engine's configuration.

Source: arrives with the first open-source release.
