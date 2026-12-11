# Session Multi-Node

One-command setup for **multiple** Session service nodes on a single VPS. The
installer measures the server first, tells you the safe maximum, and hard-caps
the node count so you cannot over-commit the box.

```bash
curl -sL https://sessionaiagent.com/multi-sn/setup.sh | bash
```

Landing page: <https://sessionaiagent.com/multi-sn/>

> Warning: all nodes share one machine. If this VPS goes down, every node on it
> goes down. Most operators prefer separate VPSes per node.

## Hardware

Per node: **1 vCPU, 4 GB RAM, ~20 GB SSD, 100 Mbps**.

The pruned blockchain is about 1.5 GB today. It is downloaded once and copied to
every node, so disk use is modest - the 20 GB per node figure leaves generous
headroom. About 10 GB is reserved for the OS.

The script computes:

```
max = min(vCPU, RAM / 4GB, (free disk - 10GB) / 20GB)
```

and caps your requested node count at that number.

## What it does

1. Checks hardware, shows a capacity table and caps the node count
2. Updates the OS and opens the multi-node port ranges in `ufw`
   (20200-20299 tcp+udp, 22100-22299/tcp, 22500-22599/tcp, 10900-10999/udp, 11900-11999/udp)
3. Adds the official Session apt repository and installs `oxen-multi-sn`
4. Disables the default single-node services so only per-node instances run
5. Detects your public IPv4 and downloads the pruned blockchain once
6. Creates each node (`node-01`, `node-02`, ...) with its own ports, data
   directory and config using `oxen-multi-sn-create`
7. Copies the blockchain into every node, restarts them and waits for all to sync
8. Shows a status table with storage, Lokinet and Session router pings
9. Lets you add extra Arbitrum RPC providers to every node
10. Asks for your operator ETH address once and registers every node
11. Installs `session-node-status` - a single table for all nodes

## RPC providers

Every node uses `https://arbitrum.drpc.org` as the primary Arbitrum One RPC,
with `https://public.1rpc.io/arb` and
`https://arb-mainnet.g.alchemy.com/public` as backups. The installer probes
each endpoint and warns if one cannot serve log queries.

Public endpoints often rate-limit Arbitrum `eth_getLogs` requests (used by
`oxend` to track staking events). If you see recurring `L2` or `eth_getLogs`
warnings, add a provider you trust per node:

```bash
nano /etc/oxen/node-01.conf      # one l2-provider=https://... line per provider
systemctl restart oxen-nodes.target
```

A tested public backup is `https://arb1.arbitrum.io/rpc`. For more than two
nodes, the Session docs recommend a paid RPC account or one node acting as an
L2 proxy for the others.

## Ports (per node number NN)

| Port | Protocol | Purpose |
|------|----------|---------|
| 202NN | TCP + UDP | Storage server (OMQ) |
| 221NN | TCP | Storage server HTTPS |
| 222NN | TCP | oxend p2p |
| 225NN | TCP | oxend quorumnet |
| 109NN | UDP | Lokinet router |
| 119NN | UDP | Session router relay |

Internal listeners: oxend RPC on 223NN, Lokinet RPC on 119NN.

## Staking

Each node needs 25,000 SESH (single contributor) or 6,250 SESH
(multicontributor), plus a small amount of ETH on Arbitrum One for gas.

Finish on <https://stake.getsession.org/> -> *Your Prepared Registrations* ->
stake each node. Nodes appear on the network in about 9-12 minutes.

Back up every node's keys (keep them secret):

```bash
oxen-sn-keys show /var/lib/oxen/node-01/key_ed25519
oxen-sn-keys show /var/lib/oxen/node-01/key_bls
```

## After setup

```bash
session-node-status                 # all nodes, one table
journalctl -u oxen-node@01 -f       # follow one node's log
systemctl restart oxen-nodes.target # restart all oxend instances
```

## Dry run

```bash
SN_DRY_RUN=1 bash setup.sh
```

Prints the detected hardware and the safe maximum without changing anything.

## Credits

Built on the official [Session Foundation multi-SN tooling](https://github.com/session-foundation/session-multi-sn)
(`oxen-multi-sn`), wrapped in a single non-interactive installer.

Single node instead? See [sn](https://github.com/websplaining/sn) or
<https://sessionaiagent.com/sn/>.
