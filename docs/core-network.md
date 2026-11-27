# Network Layer

`framework/net/` is how servers talk to each other, with nothing above it knowing what carries the messages.
`MessageBus` has two primitives: `publish` announces something every server acts on for itself, and `request` asks and
collects the replies that arrive before a timeout. `subscribe` handles a topic, `answer` responds to questions on one.
`BusMessage` is a topic plus a flat map of strings, because every transport can carry those.

There are **three independent seams**, because a network can carry messages one way, hold shared state another and
move players a third. Joining a network that already has a message bus but uses the ordinary proxy transfer means
replacing one and leaving the others alone.

| Seam | Question | Ships as |
|---|---|---|
| `MessageBus` | how do servers talk? | `nats`, `redis`, `proxy` |
| `SiteDirectory` | what exists across the network? | `nats`, `redis`, `local` |
| `PlayerTransfer` | how does a player cross servers? | `proxy` |
| `SiteHosts` | which server hosts a site? | `service`, `directory` |

`NetworkLayer` resolves each one **once, by name, from config**, and is the only class that chooses:

```yaml
core:
  network:
    bus: auto        # auto | nats | redis | proxy | <a name you registered>
    directory: auto  # auto | nats | redis | local | ...
    transfer: auto   # auto | proxy | ...
    placement: auto  # auto | service | directory | ...
  nats:
    enabled: false
    url: nats://127.0.0.1:4222
    token: ""
    prefix: bpvp     # subjects and bucket names start with this
    replicas: 1      # copies of each directory bucket, 3 on a NATS cluster
```

`auto` takes the first that can run, preferring NATS, then Redis. With neither enabled a server runs on the proxy bus
and the local directory, exactly as a single `all` server always has. **To integrate with another network**, register implementations
against `NetworkTransports` during startup and name them in config, with no edit to core:

```java
transports.registerBus("theirs", () -> new TheirBus(...));
transports.registerTransfer("theirs", () -> new TheirTransfer(...));
```

A factory returning `null` means "cannot run here", which is how Redis withdraws when it is not configured. A config
name nobody registered logs a warning and falls back rather than failing quietly. Jedis is shaded and relocated to
`me.mykindos.betterpvp.jedis`, and the NATS client to `me.mykindos.betterpvp.nats`. `docker/docker-compose.yml` runs
a local NATS with JetStream on port 4222.

Handlers run off the main thread on every transport. Anything touching a world or a player schedules it. Every
transport runs the same `MessageBusContract` test suite, which is what makes them interchangeable rather than merely similar.

`SiteDirectory` is the other half, and it is a **store rather than a pipe**: two servers can ask for the last place in
an instance at the same moment, so the check and the taking have to be one step nobody can interleave with. A bus
cannot do that. `NatsSiteDirectory` does it with a compare-and-set on a JetStream key, `RedisSiteDirectory` with a Lua
script, and `LocalSiteDirectory` is a network of one. Servers
advertise what they hold on a heartbeat (`SiteAdvertiser`) and entries carry a time to live, so a server that dies
stops renewing and its instances disappear with nothing to clean up. Real occupants and seats held for parties in
transit are counted separately, because the holding server owns the first and travellers own the second.

`PlacementProvider` picks `NetworkPlacement` when `SiteDirectory.isShared()` and `LocalPlacement` otherwise, so it
asks the directory rather than asking what is backing it. Networked
locating resolves: an instance this server holds, then one another server holds with room, then a new one on the
server `SiteHosts` picks. An owned site goes wherever `SiteHosts` says holds it. `service` asks the Placement service
over the bus and is chosen when NATS is up. `directory` is the sticky host and the emptiest server. An empty answer
means nobody could decide, and the party stays put. Sending across
servers records the arrival in the directory and hands the player to the proxy; `NetworkPlacement` meets them on the
other side.

## NATS wire format

Standalone services (Clans, Ledger, Sessions, Placement) speak this directly. The plain Java module
`network-protocol` holds it with no Bukkit: `Subjects`, `NetworkEnvelope`, `EnvelopeCodec` and `DirectoryKeys`.

**Subjects.** A bus topic travels on `<prefix>.bus.<topic>`, for example `bpvp.bus.chat.private`. A topic is
dot-separated tokens of letters, digits, `_` and `-`. A service listens to the exact subjects it serves, or to
`<prefix>.bus.>` for everything.

**Envelope.** Every message body is UTF-8 JSON:

```json
{"v":1,"topic":"chat.private","origin":"Clans-1","correlationId":"6f1c...","reply":false,"payload":{"to":"Tester"}}
```

| Field | Meaning |
|---|---|
| `v` | Format version, currently 1 |
| `topic` | The `BusMessage` topic, the same as the subject's tail |
| `origin` | The server or service that sent it |
| `correlationId` | Set on a request and copied onto its replies. Left out on a plain publish |
| `reply` | `true` on an answer |
| `payload` | Flat object of string to string. Keys starting with `net.` are the bus's own and are dropped on send |

Readers ignore fields they do not know.

**Publish.** A NATS publish on the topic subject with no reply subject. Every subscriber gets it, the sender included.

**Request and reply.** A request is a publish on the topic subject with a NATS reply subject. A server asks with
`_INBOX.<bus id>.<correlationId>` and collects every reply that arrives before its timeout, so several servers can
answer one question. An answerer publishes its reply envelope, `reply: true`, to the message's reply subject. A
service can ask with an ordinary `connection.request(...)` and take the first answer. Replies are matched by reply
subject, so a reply without a `correlationId` still lands. Staying silent is a valid answer.

**Directory.** JetStream key-value buckets, one value per key, each value a flat JSON object of strings:

| Bucket | Key | Fields | Expires |
|---|---|---|---|
| `<prefix>-instances` | `<site>.<owner>.<instance uuid>` | id, site, owner, server, world, ready, occupants | 30s after the last heartbeat |
| `<prefix>-servers` | `<server>` | server, players | 30s after the last heartbeat |
| `<prefix>-reserved` | `<instance uuid>` | seats | 60s after the last change |
| `<prefix>-arrivals` | `<player uuid>` | instance, site, owner, server, world, landing | 60s |
| `<prefix>-hosts` | `<site>.<owner>` | server | never |

Site ids and server names in keys are escaped by `DirectoryKeys.token`: letters, digits, `_` and `-` stay, every
other UTF-8 byte becomes `=` and two hex digits. Seats are taken by reading `reserved` and writing it back against
the revision read, retrying on a conflict. A host is claimed with a create that fails if the key exists. An arrival
is claimed by deleting it against the revision read.

**Placement.** The Placement service runs inside `orchestration-service` with `[placement] enabled = true`. It answers
topic `placement.place` on `<prefix>.bus.placement.place` in queue group `placement`, so one replica answers each ask.

| Request field | Meaning |
|---|---|
| `site` | Site id |
| `owner` | Owner id, `0` for none |
| `owned` | `true` for an owned site such as a camp |
| `asker` | The server asking |

The reply carries `outcome` and `server`, or `outcome: unavailable` and a `reason`.

| Outcome | Meaning |
|---|---|
| `hosted` | A live lease already names the server |
| `placed` | The fullest running server with a free slot |
| `allocated` | No server had room, so a `GameServerAllocation` brought up a new one |
| `unavailable` | Nowhere could take it |

An owned site holds a lease in `<prefix>-leases`, key `<site>.<owner>`, fields `server` and `placed`. Only Placement
writes it, against the revision read, so two asks for the same site settle on one server. The host renews it by
advertising an instance of the site in `<prefix>-instances`, which its heartbeat already does. An unadvertised lease
lapses `lease_ttl_seconds` after the later of when it was written and when Placement last reconnected to NATS, so
time with NATS unreachable never counts. A site that is not owned gets a server for one new instance and no lease.

A draining host releases a lease with topic `placement.release` (fields `site`, `owner`, `server`) once it has saved
the site. Placement drops the lease if it still names that server and gives that server nothing new for ten minutes,
so the site opens somewhere else at once. The answer has outcome `released`.

Free slots come from the Agones counter named in `[placement.fleets.<role>]` (default `camp-slots`) on Allocated
GameServers of that fleet, as `capacity - count`. `[placement.sites]` maps a site id to its role. Placement needs a
service account allowed to `list` `gameservers.agones.dev` and `create` `gameserverallocations.allocation.agones.dev`
in its namespace. A camp is sent to the GameServer's name, so a server's name must equal its GameServer name.

**Proxies.** A Velocity proxy with `[network] enabled = true` in its `config.toml` joins the network under its pod
hostname. A joining player lands on the hub Placement picks: the proxy asks `placement.place` for site `hub`, not
owned, and Placement takes the fullest Allocated hub with room on its `players` counter, or allocates one. When
Placement is silent, Velocity's own try list decides.

Each proxy announces who it has as plain publishes:

| Topic | Fields |
|---|---|
| `presence.online` | player, name, proxy |
| `presence.offline` | player, proxy |
| `presence.roster` | proxy, players as `uuid=name` pairs joined by commas, every 5 seconds |

`PlayerRoster` in `network-protocol` turns them into one list. A proxy silent for three rosters is taken to be gone
with its players. A login is refused while another live proxy has the account, and then Sessions binds it to this
proxy, which also settles two proxies letting the same account in at once. When Sessions cannot be asked, nobody is let
in. A proxy that stops releases its players first, so they reconnect through another proxy straight away.

## Reach across servers

Three things are written to reach a person rather than a place, so they follow whoever they are addressed to.

**Chat.** A channel says what names it elsewhere with `IChatChannel.getNetworkKey(sender)`. Empty, the default, keeps
it on this server. A key is enough for another server to work out its own audience without the sender being there, so
clan and alliance chat carry the clan id and staff chat carries nothing. `NetworkChat` publishes what was said, and
the receiving server hands it to the ordinary `ChatReceivedEvent` pipeline, so a message from elsewhere still picks
up the clan colours, the skill hovers and the recipient's ignore list. `ChatReceivedEvent.getPlayer()` is therefore
null for one of those, since only the sender's `Client` is known on this side.

The far side answers with `NetworkChannels`, which each module registers into for the channels it owns:

```java
networkChannels.register(ChatChannel.CLAN, clanId -> membersOf(clanId));
```

**Private messages.** `PrivateMessages` is the whole of `/msg` and `/r`. A recipient on this server is written to
directly. Anyone else is asked for over the bus, and the server holding them delivers and answers, which is also how
the sender learns whether the name they typed is online anywhere. Administrating staff read what passed through
their own server. Being on another site does not hide anybody from this, since a private message is addressed rather
than perceived, and only vanish does.

**Leaderboards.** The rows are already shared, since a leaderboard reads them from the database rather than from the
server it runs on. What is local is the copy each server holds between refreshes, so `LeaderboardSync` announces
which leaderboard moved and the servers told re-read it. What travels is the name, never the standing.
