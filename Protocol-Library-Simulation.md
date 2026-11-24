# Simulated Console

The library's tests contain a simulated console that hosts a Mii Maker network without a radio. A real `host::HostLink` and a real `link::Link` run against each other over a lossy simulated medium, so the tests exercise the same beacon, join, key derivation, CCMP, UDS, PRNN and session code as a real transfer.

The simulator is built only for tests. It is not part of the public API.

Implemented in: `sim`.

## What it models

```mermaid
flowchart LR
    client["Session on link::Link<br/>the miidrop side"] -->|"frames"| air["Air: drops a share of broadcast frames"]
    air -->|"frames"| host["Session on host::HostLink<br/>the console side"]
    host -->|"frames"| air2["Air"]
    air2 -->|"frames"| client
```

`sim::air(loss, seed)` returns two connected radios. Each implements `Radio`:

| Property | Value |
|---|---|
| Host MAC | `02:11:22:33:44:55` |
| Client MAC | `02:66:77:88:99:aa` |
| Channel | `set_channel` always succeeds; every frame reports 2437 MHz and -40 dBm |
| Loss | `loss` percent of broadcast frames are dropped in each direction; unicast frames always arrive |
| Randomness | A small linear congruential generator, seeded from `seed`, so the same seed drops the same frames |

The test keys are placeholders: slot `0x2D`, slot `0x31` and beacon keys made of one repeated byte.

## Running

`sim::run(loss, seed, host, client)`:

1. Starts the host side on its own thread: `HostLink::start` on channel 6 as node "Console", waits for a client, then sends Ready and waits for the client's.
2. On the client side, listens until a Mii Maker beacon arrives and checks its application data is `C:1` and that the node list decrypts to `["Console"]`.
3. Joins as node "PC", checks it was given node ID 2 and sees the host's name, and waits for both sides to be ready.
4. Runs the `host` and `client` behaviours given, for example one sends a Mii and the other receives it.
5. The client lingers 0.5 s, then leaves. The host side records whether it saw the client leave and how many keepalives it got.

The run uses real time with a 10 s limit for each step.

## Tests that use it

| Test | Loss | Checks |
|---|---|---|
| `client_sends` | 0 % and 25 % | The client's Mii arrives at the host unchanged apart from the sending clean-up, is accepted, and the host sees the client leave. |
| `client_receives` | 0 % and 25 % | The host's Mii arrives at the client in a full 512-byte container and is accepted. |
| `bad_record_is_rejected` | 0 % | A container whose record has a broken CRC gets a Rejected verdict. |
| `keepalives_flow` | 0 % | An idle client sends at least one keepalive, and the host sees it leave. |
