# Radio Interface

The library reaches the air only through the `Radio` trait. Everything above it (scanning, joining, hosting, the exchange) is written against the trait and runs the same on any backend. This page describes the trait and what a backend must do. The Linux implementation is described on [Linux Backend](Protocol-Linux-Backend).

Implemented in: `radio`, `radio::pcap`, `wifi::radiotap`.

## The trait

```rust
pub trait Radio {
    /// Address the radio acknowledges frames for.
    fn mac(&self) -> Mac;
    fn set_channel(&mut self, channel: u8) -> io::Result<()>;
    /// Injects a frame given without FCS.
    fn send(&mut self, frame: &[u8]) -> io::Result<()>;
    /// Waits up to `timeout` for the next frame.
    fn recv(&mut self, timeout: Duration) -> io::Result<Option<Received>>;
}

pub struct Received {
    pub info: RxInfo,   // frequency, signal, bad_fcs
    pub frame: Vec<u8>, // 802.11 frame, no radiotap header, no FCS
}
```

`&mut R` also implements `Radio`, so a caller can lend a radio to a link without giving it up.

## What a backend must provide

| Requirement | Why |
|---|---|
| Receive every frame on the channel, including frames to other addresses | Discovery uses beacons, and PRNN segments travel as broadcast data frames. |
| Inject arbitrary management and data frames | miidrop builds every frame itself, including the MAC header and sequence number. |
| Acknowledge unicast frames sent to `mac()` at the 802.11 layer | Authentication, association, the join reply and unicast data from the console expect a link-layer ACK. miidrop does not build ACK frames itself, so the hardware must send them. |
| Not wait for ACKs on broadcast frames | Nobody acknowledges them. |
| Tune to channels 1 to 13 | A host may pick any of them. |
| Report the signal of each frame | The scanner reports it. |
| Drop frames with a bad FCS, strip the FCS | The library expects clean frames. |
| Not return frames the backend itself sent | The link would otherwise see its own frames. |

## How the library uses it

```mermaid
sequenceDiagram
    participant P as scan, Link or HostLink
    participant R as Radio
    P->>R: mac()
    P->>R: set_channel(channel)
    loop
        P->>R: send(frame) for each frame due
        P->>R: recv(time left until the next timer)
        R-->>P: Received frame or None
    end
```

The scanner calls `set_channel` for each channel in turn and calls `recv` with the time left in the 120 ms dwell. `Link` and `HostLink` stay on one channel and wake for keepalives, beacons and resends.

## Radiotap helpers

Most raw-frame interfaces use radiotap headers. The library provides:

- `radiotap::parse(packet)` returns `RxInfo` and the bare frame. It strips the FCS when the flags say it is there and sets `bad_fcs`.
- `radiotap::build(frame, rate, no_ack)` returns a 12-byte radiotap header with the rate and TX flags, followed by the frame.

Field details are on [802.11 Frames and CCMP](Protocol-Frames-and-CCMP).

## Capture files

`radio::pcap` reads classic pcap files (microsecond or nanosecond, either byte order). It yields each packet with its timestamp. Link types 105 (bare 802.11) and 127 (radiotap) are the ones that matter for UDS.

A capture can be decoded offline with the same code the link uses. The command-line `decode` command does this:

1. Each packet is stripped of radiotap.
2. Each Mii Maker beacon is printed when its network, node count or application data change, with player names when the key file has the beacon key. The session key of that network is derived from the network ID and host MAC.
3. A protected data frame is matched to a network by its BSSID and decrypted with that network's key.
4. The join request or reply, or the UDS data header and the start of its payload, is printed as JSON.
5. At the end, the number of frames that authenticated and that failed is printed.

A pcap reader does not implement `Radio`; it is a separate input for offline analysis.
