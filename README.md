# Lane archive

Archived history of [Kaspa Browser](https://github.com/kaspabrowser/kaspa-browser) app lanes on Kaspa **testnet-10**: the lane's blocks
exactly as a lane feed sends them, so an app can still be replayed from its start after Kaspa's nodes have pruned those blocks (they keep
about 30 hours) and after the feed that served them is gone.

Nothing here is trusted because it is here. The browser reads this repository through `raw.githubusercontent.com` like any untrusted
source (`src/chain/lanearchive.js`, `createGithubArchiveReader`): every item is signed by a writer key the app's record names, its file
must hash to the id the index gives, its transactions are checked exactly as a feed's (ids, senders, mining proofs), and an item ends on a
Kaspa lane proof at its last block when one could still be had. Items whose blocks no node kept any more when they were written carry no
proof (`"end": null`, `"proven": false` in the index): their history rests on this archive alone, and the browser marks it unproven.

## Layout

```
lanes/<subnetwork id>/index.json                 the items in order, and `seen`: the newest chain block the writer's feed saw after them
lanes/<subnetwork id>/<firstDaa>-<lastDaa>.json.gz   one item (format: src/chain/lanearchive.js); its id is the file's SHA-256
```

A record lists the archive as

```json
"lane": { "archives": [{ "index": "https://raw.githubusercontent.com/kaspabrowser/lane-archive/main/lanes/<subnetwork id>/index.json",
                         "by": ["<writer address>"] }] }
```

Written by `tools/archive-github.mjs` in the browser's repository, which only adds items. Writer key (testnet-10):
`kaspatest:qzlhhm2meptgkew7llzzpgv6knuzy7kgt2d2nkr66afe5s3rc6v6sp4sjqn5v`.

## Lanes

| Lane | App | State |
| --- | --- | --- |
| `73fac52e00000000000000000000000000000000` | Kaspa Canvas, first lane (28 Nov 2026) | retired; its 16 lane blocks (16 paints), unproven: archived from the feed's backup after nodes pruned them |
