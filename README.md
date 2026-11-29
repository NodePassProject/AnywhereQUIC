# AnywhereQUIC

A client-side QUIC version 1 implementation in Swift, used by [Anywhere](https://github.com/NodePassProject/Anywhere)
for its QUIC-based transports. It covers RFC 9000, RFC 9001, RFC 9002 and RFC 9221 (DATAGRAM frames).

The package performs no I/O of its own. The caller owns the UDP socket, the clock, the timers and
the TLS 1.3 handshake; `QUICConnection` turns received datagrams into events and produces the
datagrams to send.

## Usage

```swift
import AnywhereQUIC

let connection = QUICConnection(
    transportParameters: transportParameters,
    path: QUICPath(local: localAddress, remote: serverAddress),
    tls: tlsProvider,
    now: .now
)

connection.receive(datagram, from: path, now: .now)
for event in connection.drainEvents() {
    handle(event)
}

while let (datagram, path) = connection.write(now: .now) {
    socket.send(datagram, to: path.remote)
}
connection.finishWriting(now: .now)
timer.arm(at: connection.nextTimeout)
```

`write(into:now:)` writes into a caller-owned buffer instead of allocating a `Data` for every
datagram. `handleTimeout(now:)` is called when the timer fires, followed by `drainEvents()` and
another write sequence.

## Features

- Bidirectional and unidirectional streams with flow control: `openStream(bidirectional:)`,
  `send(_:on:fin:)`, `finishSending(on:)`, `resetStream(_:errorCode:)`, `stopSending(on:errorCode:)`
  and `extendReceiveWindow(for:by:)`.
- Unreliable datagrams: `sendDatagram(_:)` and `sendDatagrams(_:)`, delivered as `.datagramReceived`.
- Loss recovery per RFC 9002 with pluggable congestion control: `QUICNewRenoCongestionController`
  (default), `QUICCubicCongestionController`, `QUICBBRCongestionController` and
  `QUICBrutalCongestionController`, switchable at runtime with `setCongestionController(_:now:)`.
- Pacing, path MTU discovery (`QUICSettings.pmtudProbes`) and keep-alive.
- Connection migration with path validation: `migrate(to:immediately:now:)`.
- Deferred certificate verification: a TLS provider returns `.verifyPeer(certificates:)`, and the
  result is reported later with `completePeerVerification(error:now:)`.
- TLS keying material exporter: `exportKeyingMaterial(label:context:length:)`.
- The client's Initial CRYPTO data is split into reordered frames mixed with PING and PADDING, with
  the TLS server name split across frames.
- `QUICInitialPeek` decrypts a client's Initial packets (version 1 or 2) and returns its CRYPTO data,
  for code that inspects QUIC traffic on the path.

## TLS

The handshake itself comes from the caller through `QUICTLSProvider`:

```swift
public protocol QUICTLSProvider: AnyObject {
    func startHandshake(localTransportParameters: Data) throws -> [QUICHandshakeAction]
    func receiveCryptoData(_ data: Data, at level: QUICEncryptionLevel) throws -> [QUICHandshakeAction]
    func exportKeyingMaterial(label: String, context: Data, length: Int) throws -> Data
    func completePeerVerification(error: (any Error)?) throws -> [QUICHandshakeAction]
}
```

The provider returns `QUICHandshakeAction`s to send CRYPTO data, install handshake and application
secrets, pass the server's transport parameters, request peer verification and finish the handshake.
`TLS_AES_128_GCM_SHA256`, `TLS_AES_256_GCM_SHA384` and `TLS_CHACHA20_POLY1305_SHA256` are supported.

## Documents

- [Concurrency.md](Concurrency.md): threading rules, the single-driver model, timers, pacing and callbacks.
- [Exclusions.md](Exclusions.md): what is intentionally not implemented and where behaviour differs from the RFCs.

## Requirements

iOS 18, macOS 15, tvOS 18 or watchOS 11; Swift tools 6.4.
