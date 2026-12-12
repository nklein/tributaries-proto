# tributaries-proto

Protocol definitions for **Tributaries**: small, independent programs that pass streams of numbers to one another. Cameras feed models and models feed audio and visual renderers. Adapters bridge the gaps.

This repository holds only the spec. Write a component in any language with gRPC support, generate code from these `.proto` files, and it can be wired to every other Tributaries component.

## The pieces

| Kind | Input | Output | Example |
|---|---|---|---|
| Source | none | frames | camera people-tracker |
| Adapter | frames | frames | positions to pairwise distances, or distances to coupling weights |
| Model | frames | frames | networked Kuramoto oscillators, Lorenz system |
| Collator | frames from several upstreams | frames | merging two cameras |
| Sink | frames | none | sonifier, visualizer |

There is no special multicaster. Any number of subscribers can read from one output.

## Frames

A component outputs a stream of `Frame`s. Each frame is a **complete snapshot**: it lists every entry that exists right now. If you are familiar with TUIO, this combines its "alive" and "set" messages ([TUIO](https://tuio.org/)):

- An ID in this frame but not in the previous one has **appeared**, for example when a person walks into view.
- An ID in the previous frame but missing from this one has **disappeared**.

No separate add or remove messages exist, so a dropped frame can never leave a stale entry behind. A component that wants add and remove events computes them by comparing consecutive frames.

The `PortType` declares what the entries look like:

- `key_kind`: `SINGLE` (one ID per entry, such as a person), `PAIR_SYMMETRIC` (two IDs per entry where each unordered pair (a,b) appears once), such as distance between people), or `PAIR_ASYMMETRIC` (two IDs per entry where both (a,b) and (b,a) will be in the frame, such as the influence of one on another).
  A pair may be (a,a), such as a person's distance to themselves. Components that pair up entities include these self-pairs, so that one person alone still gives a frame with one entry instead of an empty frame, which would mean nobody is there.
- `dimension`: the number of values per entry, such as 1, 2, or 3.

The `KEY_KIND_SINGLE` indicates the entries will be `Entry` values which contain a `Key` and a list of values.
The `KEY_KIND_PAIR_*` types indicate the entries will be `PairedEntry` values which contain two `Key` values
and a list of data values.


For example, this is one possible camera-to-sound chain:

```
camera            SINGLE,           dim 2   (x, y) per person
  → distances     PAIR_SYMMETRIC,   dim 1   d² = (x₁-x₂)² + (y₁-y₂)²
  → weights       PAIR_SYMMETRIC,   dim 1   K / (d² + ε²)
  → Kuramoto      SINGLE,           dim 1   phase per person
  → sonifier
```

Values are `double`s. A component has at most one input type and one output type. Mismatches are fixed by inserting an adapter.

## Services

| Service | Served by | Called by | Purpose |
|---|---|---|---|
| `RegistryService` | control plane | factories | Factories announce themselves at startup. |
| `FactoryService` | each factory | control plane | Describe what it makes, and create instances. |
| `InstanceService` | each instance | control plane | Start, pause, reset, connect, configure, report status, and exit. |
| `StreamService` | each instance with output | downstream instances | `Subscribe` returns a server stream of frames. |

A factory describes its component with `FactoryInfo`:

- `name` and `description`.
- `max_instances`: maximum number of instances that may exist at once.
- `input` and `output` ports: each with a `PortType`, plus bounds on how many entries per frame it can handle.
- `upstreams`: how many upstream instances it can connect to. This is usually one, more for a collator, and zero for a source.
- `configuration_schema`: an optional [JSON Schema](https://json-schema.org/) for the instance's configuration.

`Bounds` with no `max` means unbounded (`*`).
Similarly, a missing `max_instances` means unbounded (`*`).

### Hosting several factories in one process

A gRPC server routes calls by service name, so one port can serve only one `FactoryService`. To host several component types on one port, such as a library of adapters, that single `FactoryService` serves all of them. Every `Describe` and `CreateInstance` request carries a `factory_name`, which matches the `FactoryInfo.name` of the factory it's for. Each factory still registers separately, with the same `factory_endpoint`. Names must therefore be unique per endpoint, and instance IDs must be unique across every factory that shares an endpoint.

### Lifecycle

1. The control plane starts, and each factory calls `RegisterFactory` with its `FactoryInfo` and endpoint. Several factories may share an endpoint.
2. The control plane calls `CreateInstance` on a factory, naming it with `factory_name`, and receives the instance's control and data endpoints.
3. The control plane calls `Connect` on the instance with its upstreams' data endpoints. The instance then calls `Subscribe` on each upstream, giving its own ID as `subscriber_instance_id`.
4. `Start`, `Pause`, and `Reset` control the instance while it runs. `Reset` clears internal state, such as oscillator phases, without changing whether the instance is running.
5. `Configure` replaces an instance's configuration, even while it runs, and `GetConfiguration` reads it back.
   `GetStatus` reports the run state, whether each upstream subscription is connected, and who is subscribed to the instance's output.
6. `Exit` shuts the instance down.

### Configuration

An instance's configuration is a JSON object, such as an adapter's scaling weights or a model's coupling constant. `Configure` always replaces the whole configuration; fields it leaves out return to their defaults. A factory may publish a JSON Schema for it in `FactoryInfo.configuration_schema`, so the control panel can offer sliders and drop-downs.

### Slow consumers

Only the newest frame matters. A server may skip frames for a subscriber that falls behind, and `seq` gaps are normal.

## Colors

Components that draw IDs color each one the same way, so that an ID looks the same
in every window. In HSV:

- **hue:** the CRC-32 of the ID's UTF-8 bytes, mod 360, in degrees. This is the
  CRC-32 that zlib and PNG use: Python's `zlib.crc32`, Go's `hash/crc32.ChecksumIEEE`.
- **saturation:** 0.65.
- **value (brightness):** 0.95.

For example, `d1` is hue 22°, `#f28f55`; `w1` is hue 100°, `#89f255`; and `w2` is
hue 190°, `#55d8f2`. These come from rounding each RGB channel to the nearest of
0 to 255. Test against them.

## Using this spec

The module lives in the Buf Schema Registry as `buf.build/nklein/tributaries-proto`.

**Option 1: generated SDKs (no extra tools).** The BSR builds installable packages for npm, pip, Go, and other ecosystems ([Generated SDKs](https://buf.build/docs/bsr/generated-sdks/)). Install the package for your language, and you're done.

**Option 2: a Buf dependency.** In your own `buf.yaml`:

```yaml
version: v2
deps:
  - buf.build/nklein/tributaries-proto
```

Then run `buf dep update` and `buf generate` ([dependency management](https://buf.build/docs/bsr/module/dependency-management/)).

**Option 3: a git submodule.**

```sh
git submodule add https://github.com/nklein/tributaries-proto.git third_party/tributaries-proto
protoc -I third_party/tributaries-proto/proto ...
```

Clone with `--recurse-submodules`, and run `git submodule update --remote` to move to a newer spec ([Pro Git: Submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules)).

### Building with an AI coding agent

Copy [`templates/component/CLAUDE.md`](templates/component/CLAUDE.md) into the root of your component's repository. It tells the agent what services to implement, and how to handle frames and concurrency.

### Browsers

Browsers can't speak plain gRPC. The Connect protocol serves the same services to browsers without a proxy, which suits web-based control panels and renderers ([Connect](https://connectrpc.com/docs/introduction)).

## Not yet specified

- Health checks or heartbeats, so the control plane notices when a factory or instance disappears.

## References

- [gRPC core concepts](https://grpc.io/docs/guides/concepts/), including server-streaming RPCs.
- [Protocol Buffers JSON mapping](https://protobuf.dev/programming-guides/json/), for debugging frames as JSON.
- [Buf Schema Registry](https://buf.build/docs/bsr/).
- [TUIO](https://tuio.org/), the tracking protocol whose frame model this borrows.
