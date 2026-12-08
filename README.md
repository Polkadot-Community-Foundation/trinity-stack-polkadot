# trinity-stack-polkadot

The [Trinity stack descriptor](https://github.com/paritytech/trinity-user-agents/blob/main/docs/rfcs/trinity-stack-descriptor.md)
for Polkadot as the Polkadot Community Foundation's apps use it: the relay chain with Asset Hub (1000), People (1004) and
Bulletin (1010), public RPC endpoints, and the services PCF runs for its apps.

```
https://stack.api.pcf.network/.well-known/trinity-stack.json
```

The pointer, as a link or QR code:

```
polkadotapp://stack?key=0xdcddb708759dade2e3850368ce0add2072f424ba53f1a2128f3339d646cffe28&url=https%3A%2F%2Fstack.api.pcf.network%2F.well-known%2Ftrinity-stack.json
```

The descriptor is signed with the stack's key `0xdcddb708759dade2e3850368ce0add2072f424ba53f1a2128f3339d646cffe28`, which readers holding the pointer check.

The RPC lists are the nodes PCF's apps use for each chain: public endpoints that report the chain's genesis hash, are
fresh, take bursts of reads without rate limiting, and serve both the `chainHead_v1` and the legacy
`state_*`/`author_*` methods. People endpoints also serve the statement store, because the descriptor marks that
chain `statementStore`, and Bulletin endpoints take 2.5 MiB requests. Endpoints whose URL carries an access token are
left out, since this repository is public.

The `hop` list holds the Bulletin collators whose public RPC reaches the collator itself: on every connection
`system_localPeerId` is the collator's peer id and `system_nodeRoles` is `Authority`, the `hop_*` methods are served,
and a 2,000,000-byte `hop_submit` reaches the node. Each URL is one node, because a HOP blob stays on the node that
received it.

`stun` names the public STUN server of the TURN provider behind `turn`; relayed candidates come from `turn`, which
issues short-lived credentials.

## Files

| File                             | What it is                                                                                                                         |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `model.json`                     | The source: the descriptor without `$v`, `sequence` and `generation`                                                               |
| `.well-known/trinity-stack.json` | The rendered descriptor this site serves                                                                                           |
| `publish-state.json`             | The last `sequence` and content hash, so `sequence` only rises                                                                     |
| `chainspecs/`                    | Light-client specs (`*.smol.json`) and the Bulletin raw spec, named by content hash. The other full specs are pinned upstream URLs |
| `scripts/check-dotns.mjs`        | Compares `dotns` with the dotNS protocol registry; CI runs it daily and on every change                                            |
| `scripts/check-valid-until.mjs`  | Fails 14 days before `validUntil`, the cue to publish again; CI runs it with the dotns check                                       |

## Publishing a change

Edit `model.json`, sign it with the stack's key and commit all three files together. The generation is the relay chain's genesis hash.

```bash
truapi-host stack publish model.json \
  --generation 0x91b171bb158e2d3848fa23a9f1c25182fb8e20313b2c1eb49219da7a70ce90c3 \
  --out . --state publish-state.json --signing-key-file <key file>
```

Check what is served:

```bash
truapi-host stack verify https://stack.api.pcf.network/.well-known/trinity-stack.json --key 0xdcddb708759dade2e3850368ce0add2072f424ba53f1a2128f3339d646cffe28
```
