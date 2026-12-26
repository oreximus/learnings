# Marathon Notes

## Topic: Exploring Freenet, what it is? and How we can use it?

### What is freenet, what I understood?



### How we can use it?

### Practical Implementation?

### My Opinions in the end!

## Extras:

### River; group chat app on Freenet

River is a group chat app whose backend is a global peer-to-peer network instead of cloud servers.
Nobody runs a server for River, and nobody self-hosts. Every room lives on Freenet, a network made
up of the computers of the people who run it. The network caches and serves each room from nodes
near whoever is asking, so a busy room gets more capacity as it gets more popular. In the server
model, that traffic is a bill someone has to pay.

### Wait, no backend?

Most apps you use are shaped like this:

```
your browser  ──▶  servers you operate  ──▶  a database you operate
```

River is shaped is this:

```
your browser  ──▶  Freenet, a global peer-to-peer network
                   (that nobody operates for River)
```

![img01](imgs/img01.png)

There is a no backend behind River that anyone runs or pays for. River is a chat app, and it shows
that an application built this way needs no backend at all. You install Freenet once, and any number
of apps can run on it the same way.

River is decentralized in the original sense of the word: no servers, no company, and no blockchain,
token, or coins anywhere. It is code running on a shared network.

**Connect to the Freenet and Using River**:

![img02](imgs/img02.png)

### How it works

- On Freenet, the unit of deployment is a *contract*: a small piece of WebAssembly that defines what
valid state looks like and how it is allowed to change. A River room is one such contract. Its state
(members, messages, bans, encryption keys) lives on the network, replicated across the nodes that
care about it. Every change is cryptographically signed, so any node can verify it without trusting
anyone.

That design has three consequences:

- `A room outlives its creator's session`: It stays available on the network whether or not the
person who made it is online.
- `Popularity adds capacity`: A room in demand is cached on more nodes, so it gets faster and more
resilient as it grows, not slower.
- `State is self-validating`: Every message and membership change carries its own signature, so
anyone can host or migrate a room's data without being able to forge it.

Freenet uses small-world routing, so any node can locate any contract in a logarithmic number of
hops. That is how River rooms scale without servers.

### Why Not Matrix, Discord, or Signal?

- Those systems decentralize to different degrees, but each keeps servers somewhere:

**Discord, Slack, Signal**: `Where the servers are`: Central servers operated by a company, No 
company server. `What River does instead`: The Freenet network hosts each room.
**Matrix**: `Where the servers are`: Federated homeservers, each one run by someone, `What River does instead`: No homeserver
to choose or operate
**Nostr**: `Where the servers are`: Relays, which are servers. `What River does instead`: No relays,
Nodes cache the rooms people ask for
**Briar, Tox**: `Where the servers are`: None, but device to device, so both parties must be online
`What River does instead`: Rooms persist on the network when their creator is offline

### Features

- Real-time group chat
- Public rooms and private rooms (end-to-end ecrypted)
- One-clich invite links
- Invitation-tree moderation (manage or ban anyone you invited or anyone downstream)
- Native desktop app (Windows, macOS, and Linux) and browser UI
- Scriptable from the command line with `riverctl` (useful for bots and AI agents)

### WebAssembly:

**source**: https://webassembly.org/

 - WebAssembly (abbreviated Wasm) is a binary instruction format for a stack-based virtual machine.
Wasm is designed as a portable compilation target for programming languages, enabling deployment
on the web for client and server application.

**Efficient and fast**

- The Wasm `stack machine` is designed to be encoded in a size and load-time-efficient `binary format`.
WebAssembly aims to execute at native speed by taking advantage of `common hardware capabilities`
available on a wide range of platforms.

**Open and debuggable**

- WebAssembly is designed to be pretty-printed in a `textual format` for debugging, testing,
experimenting, optimizing, teaching, and writing programs by hand. The textual format will be used
when `viewing the source` of Wasm modules on the web.

**Safe**

- WebAssembly descibes a memory-safe, sandboxed `execution environment` that may even be implemented
inside existing JavaScript virtual machines. When `embedded in the web`, WebAssembly will enforce
the same-origin and permissions security policies of the browser.

**Part of the open web platform**

- WebAssembly is designed to maintain the versionless, feature-tested, and backwards-compatible
`nature of the web`. WebAssembly modules will be able to call into and out of the JavaScript
context and access browser functionality through the same Web APIs accessible from JavaScript.
WebAssembly also supports `non-web` embeddings.

### QUIC

QUIC is a modern, encrypted transport-layer network protocol—originally designed at Google and standardized by the IETF (RFC 9000)—that runs over UDP to deliver faster, more resilient connections than classic TCP + TLS. It serves as the transport backbone for HTTP/3. [1] (https://en.wikipedia.org/wiki/QUIC), [2] (https://www.chromium.org/quic/), [3] (https://www.youtube.com/watch?v=BTvBqPX4vLY&t=17), [4] (https://www.rfc-editor.org/info/rfc9000/)

Why it exists

Traditional TCP lives deep in OS kernels and middleboxes, making big upgrades slow. By layering reliability, congestion control, and encryption on top of UDP, QUIC can evolve in user space while keeping compatibility with existing routers and firewalls (with automatic fallback to TCP when UDP is blocked). [1] (https://www.zscaler.com/blogs/product-insights/quic-secure-communication-protocol-shaping-future-of-internet), [2] (https://www.chromium.org/quic/), [3] (https://en.wikipedia.org/wiki/QUIC)

Key features

• Faster handshakes: Combines transport setup and TLS 1.3 security into a single round trip—and supports 0-RTT resumption for returning connections (with replay-attack trade-offs to consider). [1] (https://blog.cloudflare.com/the-road-to-quic/), [2] (https://www.checkpoint.com/cyber-hub/network-security/what-is-quic/), [3] (https://www.rfc-editor.org/info/rfc9000/)
• No cross-stream head-of-line blocking: Independent bidirectional or unidirectional streams share one connection, so a dropped packet in one stream doesn't stall unrelated streams. [1] (https://www.f5.com/glossary/quic-http3), [2] (https://blog.cloudflare.com/the-road-to-quic/), [3] (https://www.rfc-editor.org/info/rfc9000/)
• Built-in encryption: Encrypts headers and payloads by default, reducing middlebox "ossification". [1] (https://www.checkpoint.com/cyber-hub/network-security/what-is-quic/), [2] (https://en.wikipedia.org/wiki/QUIC), [3] (https://blog.cloudflare.com/the-road-to-quic/)
• Connection migration: Uses Connection IDs instead of tying sessions strictly to IP/port tuples, letting mobile users switch between Wi-Fi and cellular data with less disruption. [1] (https://www.youtube.com/shorts/NgWeyDIfbOw), [2] (https://www.rfc-editor.org/info/rfc9000/), [3] (https://blog.cloudflare.com/the-road-to-quic/)
• Better loss recovery & extensibility: Monotonic packet numbers and cleaner congestion-control feedback. [1] (https://blog.cloudflare.com/the-road-to-quic/), [2] (https://www.chromium.org/quic/), [3] (https://www.f5.com/glossary/quic-http3)

Common uses & trade-offs

• Where you see it: HTTP/3 web browsing, video streaming, DNS-over-QUIC, and enterprise protocols like SMB over QUIC. [1] (https://www.geeksforgeeks.org/javascript/quic-protocol/), [2] (https://en.wikipedia.org/wiki/QUIC)
• Gotchas: UDP rate-limiting or blocking on some networks, plus trickier TLS inspection for enterprise firewalls. [1] (https://www.zscaler.com/blogs/product-insights/quic-secure-communication-protocol-shaping-future-of-internet), [2] (https://en.wikipedia.org/wiki/QUIC)
For protocol specs and updates, see QUIC on Wikipedia, The Road to QUIC on Cloudflare Blog, or QUIC Protocol on GeeksforGeeks. [1] (https://en.wikipedia.org/wiki/QUIC), [2] (https://blog.cloudflare.com/the-road-to-quic/), [3] (https://www.geeksforgeeks.org/javascript/quic-protocol/)
Are you looking into QUIC for development, networking/troubleshooting, or general learning? Sharing your browser or OS and goal (such as comparing QUIC vs. TCP, checking HTTP/3 in DevTools, or disabling QUIC on a network) lets me give targeted steps.


**extra references**:

https://developers.cloudflare.com/speed/optimization/protocol/0-rtt-connection-resumption/
