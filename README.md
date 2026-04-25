# sats-ops

Stub operator-ops repo for [satsforcompute](https://github.com/satsforcompute/satsforcompute) — the canonical Sats for Compute marketplace.

The bot dispatches privileged actions (boot a fresh dd-agent, set its
`agent_owner` to the customer's GitHub identity) here via
`workflow_dispatch`. The bot itself never holds DevOpsDefender write
credentials — this repo is the actuator.

## Status

These are **stub workflows** that drive the bot's state machine
end-to-end without doing real cloud provisioning. They:

- Echo the inputs the bot dispatched.
- For `boot-agent`: derive a deterministic fake `agent_id` from the
  `claim_id` (so re-dispatch is idempotent — see the [contract](https://github.com/satsforcompute/satsforcompute/blob/main/OPS_REPO.md#idempotency-contract)).
- For `owner-update`: skip the real `/owner` call.
- Both write the resulting manifest back to the bot via
  `claim.update`.

Production operators replace the bodies with real provisioning and
real DevOpsDefender `/owner` calls. The contract (inputs, outputs,
idempotency) doesn't change — see
[OPS_REPO.md](https://github.com/satsforcompute/satsforcompute/blob/main/OPS_REPO.md)
for the full spec.

## Configuration

Workflows call back into the bot with a tool-API token. Set:

| name (kind)              | value                                |
| ---                      | ---                                  |
| `BOT_URL` (variable)     | `https://bot.satsforcompute.com`     |
| `STATE_REPO` (variable)  | `satsforcompute/test-claims`         |
| `BOT_TOOL_API_TOKEN` (secret) | matching `SATS_TOOL_API_TOKEN` on the bot |
| `STATE_GITHUB_TOKEN` (secret) | fine-grained PAT with issue:read on `STATE_REPO` |

## License

MIT.
