# proto/

Packages the agent shares with CBSCode's control plane, so that both sides speak and decide the same way.

| Folder | What will live there |
|---|---|
| `cbscode_link/` | transport and enrollment |
| `cbscode_mask/` | masking: what is removed from content before it leaves the machine |
| `cbscode_policy/` | the policy engine: classification of tool calls into tiers, and decisions |
| `cbscode_proto/` | the link protocol and its message contracts |

Source: arrives with the first open-source release.
