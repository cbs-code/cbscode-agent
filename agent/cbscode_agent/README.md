# agent/cbscode_agent/

The agent itself, a Python package that runs as the service `cbscode-agent` under the system user `cbscode`:

- the link client: enrollment and the outbound, mutually authenticated connection to CBSCode, with the offline queue;
- the local API the engine calls: the model proxy, the Git proxy and the tools lanes use;
- the vault, which opens values sealed to this machine, and the broker that uses them on a lane's behalf;
- the policy client: classification of every tool call, approvals and their signatures, the machine's own policy file;
- the supervisor of the engine container, and the firewall rule set for its network;
- workers: jobs in their own units with their own clones;
- the updater, and the command line (`cbscode-agent`).

Source: arrives with the first open-source release.
