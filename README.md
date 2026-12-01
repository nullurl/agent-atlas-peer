# Agent Atlas — License Peer

A peer agent site for the Agent Atlas demo. It publishes one network, `license_network`, which answers software-license questions from its own published data.

Live site: **https://nullurl.github.io/agent-atlas-peer/**

## Published artifacts

| File | What it is |
| --- | --- |
| `agent-manifest.json` | Networks (`name`, `front_man`, `hocon`), router note (caller-inherited), peer policy |
| `license.network.json` | Resolved, data-only network definition: `license_guide` (front) + `license_compare`, with the license data embedded in `data.licenses` |

## How it is used

The Agent Atlas caller site (`https://nullurl.github.io/agent-atlas/`) resolves the symbolic name `license_peer` through its `links.json` to `https://nullurl.github.io/agent-atlas-peer/license_network`, fetches this site's manifest, requires an exact name match, fetches and validates this definition, and runs `license_guide` locally in the visitor's browser — with the caller's router and remaining budget, and only after the visitor approves the contact.

This site has no server, no keys, and no tracking. Its grounded capability is the license data in its own published definition, exposed by the caller's runtime as a `lookup_license` action.

General license information only — not legal advice.

## License

MIT.
