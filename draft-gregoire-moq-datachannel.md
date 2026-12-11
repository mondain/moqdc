---
title: "Labeled Data Channels over Media Over QUIC Transport, with WebRTC DataChannel Interworking"
abbrev: "MOQT Data Channels"
category: info

docname: draft-gregoire-moq-datachannel-latest
submissiontype: IETF
number:
date:
consensus: false
v: 3
area: "Applications and Real-Time"
workgroup: "Media Over QUIC"
keyword:
 - MOQ
 - MOQTransport
 - WebRTC
 - DataChannel
venue:
  group: "Media Over QUIC"
  type: "Working Group"
  mail: "moq@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/moq/"
  github: "mondain/moqdc"
  latest: "https://mondain.github.io/moqdc/draft-gregoire-moq-datachannel.html"

author:
 -
    fullname: Paul Gregoire
    organization: Red5
    email: paul@red5.net
# Co-author: copy this block, uncomment, and fill in.
# -
#    fullname: TBD
#    organization: TBD
#    email: TBD

normative:
  RFC8259:
  MOQT: I-D.draft-ietf-moq-transport

informative:
  RFC8831:
  RFC8832:
  MOQMI: I-D.draft-cenzano-moq-media-interop
  MOCHA-CHAT: I-D.draft-jennings-moq-mocha-chat
  MOQ-SOCKET: I-D.draft-lcurley-moq-socket
  C4M: I-D.draft-ietf-moq-c4m

--- abstract

WebRTC applications commonly use the DataChannel ({{RFC8831}}) for low-latency
application messaging next to media. Media Over QUIC Transport (MOQT) has no
equivalent: it is a publish/subscribe protocol and offers no bidirectional,
labeled message channel. This document defines a naming and payload convention
that carries labeled, many-to-many application messages over ordinary MOQT
tracks, requiring no MOQT extension and no relay change. It also defines how a
server bridges such a channel to WebRTC DataChannels so that MOQT clients and
WebRTC clients on the same application and label exchange messages with one
another.

--- middle

# Introduction

A WebRTC DataChannel {{RFC8831}} gives two peers a set of labeled channels,
each reliable or unreliable, each carrying text or binary messages. Servers
that terminate WebRTC commonly add a second layer on top of it: messages sent
on a label within an application are fanned out to every peer of that
application and label, and delivered to server-side application code.
Applications use this for chat, presence, signalling, telemetry, and control of
the media session.

An application that moves from WebRTC to MOQT, or runs both, loses this
facility. MOQT can carry the bytes, since it is content agnostic, but there is
no agreed way to say which track is the channel, how a message maps to an
object, how unreliable delivery is requested, or how a WebRTC peer and a MOQT
peer end up on the same channel.

This document specifies that convention. It adds nothing to MOQT and needs
nothing from relays beyond ordinary publish, subscribe and namespace handling,
so it works unchanged over native QUIC and over WebTransport.

A raw bidirectional transport stream was considered as the carrier and
rejected. Where every bidirectional stream is a MOQT request stream it is not
available to applications, and a side channel would be invisible to relay
peering, to clustering, and to third-party clients.

# Conventions and Definitions

{::boilerplate bcp14-tagged}

Application:
: A namespace prefix naming the service, for example "live". It corresponds to
  the scope in which WebRTC peers join.

Label:
: A UTF-8 string naming one channel within an application. It corresponds to
  the DataChannel label of {{RFC8831}}.

Client:
: A MOQT endpoint that sends or receives channel messages.

Hub:
: The server-side endpoint that republishes every routed message for an
  application and label so that all clients can receive it.

Bridge:
: Server logic that joins the hub to the application's WebRTC DataChannel
  fan-out. A deployment without WebRTC has a hub and no bridge.

# Model

Each client publishes one track per label under a namespace of its own. The
server ingests those objects and routes each message to every other participant
of the application and label: other MOQT clients, WebRTC peers, server-side
application code, and other nodes of a cluster. For MOQT clients, routing is
realized by the hub republishing the message onto one shared track per label,
to which every client subscribes.

~~~ ascii-art
MOQT clients  ----publish [app,_dc,id]/label---->  server
                                                     |
                                                     v
                                       application fan-out
                                (WebRTC peers, cluster, app code)
                                                     |
MOQT clients <---subscribe [app,_dc]/label----  hub republish
~~~
{: #fig-model title="Message flow"}

A client needs only the ability to publish and subscribe, which every MOQT
session offers by default. The convention is therefore usable by generic MOQT
clients.

# Naming {#naming}

The reserved namespace component "\_dc" marks channel namespaces.

Hub namespace:
: \[ \<app\>..., "\_dc" \]. The hub publishes track \<label\> in this
  namespace. Clients subscribe to it.

Client namespace:
: \[ \<app\>..., "\_dc", \<client-id\> \]. A client publishes track \<label\>
  in this namespace.

\<app\>... is one or more components mapping to the application path. A server
that treats sub-paths of an application as rooms MAY collapse them to the
application, so that \[live, room1, \_dc, x\] and \[live, \_dc, y\] share one
channel.

\<client-id\> is chosen by the client and is the default sender identity
({{sender}}). A namespace whose last component is "\_dc" is a hub namespace. A
namespace with at least three components whose second-to-last component is
"\_dc" is a client namespace. Namespaces under "\_dc" MUST NOT be advertised as
media in a catalog.

A client sends messages with PUBLISH for each label, or with PUBLISH_NAMESPACE
followed by PUBLISH in response to a SUBSCRIBE_NAMESPACE from the server. A
client receives with SUBSCRIBE to \[ \<app\>..., "\_dc" \]/\<label\>, or with
SUBSCRIBE_NAMESPACE to \[ \<app\>..., "\_dc" \].

A hub track for a label exists once any participant, MOQT or WebRTC, has sent
on that label. A subscribe to a label nobody has used MAY fail. A relay MAY
hold such a subscribe until the track appears.

# Object Mapping

One message is one group containing one object, with object id 0, on both
client and hub tracks. Group ids on a track MUST increase by one per message.
Because every message is an independent group, a subscriber that joins late or
loses a group loses only that message, and no message depends on another. No
history is replayed to a new subscriber.

# Payload {#payload}

A text message is a UTF-8 JSON object {{RFC8259}}. Any other payload is binary
and is passed through unchanged. A text payload that is not a JSON object is
discarded, matching the behavior of the server side of the WebRTC DataChannel
this convention interworks with.

To classify an object, a receiver applies, in order:

1. if the object carries a text indicator (for example the UTF-8 text
   extension of {{MOQMI}}), it is text;
2. otherwise, if the payload parses as a JSON object, it is text;
3. otherwise it is binary.

A sender without extension support MAY send bare JSON.

The hub adds two members to every routed JSON object:

dcLabel:
: The label. Always set by the hub, overriding any value supplied by the
  sender.

senderName:
: The sender identity. Set to the client-id of the sending client unless the
  object already carries one (see {{sender}}).

Example, as received by every subscriber of \[live,\_dc\]/chat:

~~~ json
{"message":"hi","dcLabel":"chat","senderName":"alice"}
~~~

Hub text objects SHOULD carry the text indicator described above. Binary
objects carry no such indicator.

# Reliability {#reliability}

Reliable, ordered delivery is the default. A track carries each message in its
own group on a stream, and group ids give ordering.

Unreliable delivery is the analog of an unreliable DataChannel. A label
designated unreliable is sent with the datagram forwarding preference, so a
message is not retransmitted and may arrive out of order or not at all. A
message sent this way MUST fit in one QUIC datagram; implementations SHOULD NOT
send more than 1200 bytes of payload and MUST drop, not fragment, a larger
message.

Designation of a label as unreliable is a property of the hub's configuration.
There is no per-message signalling in this revision.

\[OPEN\] The WebRTC DataChannel negotiates reliability per channel in DCEP
{{RFC8832}} (ordered, max retransmits, max lifetime). Is a MOQT-side equivalent
worthwhile, for example a track property, or is label-level server
configuration sufficient?

# WebRTC DataChannel Interworking {#webrtc}

The bridge presents the channel to WebRTC peers as an ordinary DataChannel and
to MOQT clients as the tracks above. It SHOULD behave as follows.

* A WebRTC DataChannel with label L in application A is the same channel as hub
  track \[A,\_dc\]/L. A message from a WebRTC peer is delivered to the hub, to
  every other WebRTC peer on L, to other cluster nodes, and to server-side
  application code.

* A message from a MOQT client is delivered to every WebRTC peer on L, to the
  hub, to other cluster nodes, and to server-side application code, exactly as
  if a WebRTC peer had sent it.

* Payload type maps by SCTP payload protocol identifier {{RFC8831}}: the string
  identifiers (51 and 56) map to text and the binary identifiers (53 and 57)
  map to binary. An empty message maps to an empty object of the corresponding
  type.

* A WebRTC peer does not receive its own message. A MOQT client does
  ({{sender}}).

* Fan-out and cluster distribution are those the server already applies to
  WebRTC; this document does not define them.

* A message that asks the server to execute an application-defined call (for
  example an RPC member in JSON) is not executed when it originates from a MOQT
  client unless the server defines this explicitly. It is fanned out as a plain
  message.

# Sender Identity and Echo {#sender}

The hub track for a label is shared by all subscribers, so a MOQT sender
receives its own message. A client MUST ignore an object whose senderName
equals its own client-id. Binary objects carry no sender; a client that needs
to suppress echo of binary messages must tag its own payloads.

Because senderName is client supplied if present, a server SHOULD set it from
the authenticated client-id and not trust a value in the payload when
authorization is enabled ({{authorization}}). Two sessions announcing the same
client-id share one identity; the later announcement wins.

Messages cannot be addressed to a single peer, because the hub track is shared.
An application that needs addressed messages uses a label per recipient.

# Authorization {#authorization}

This convention uses only MOQT namespace operations, so existing
namespace-scoped authorization applies unchanged. With token-based
authorization {{C4M}} a client needs:

publish:
: a grant covering \[ \<app\>..., "\_dc", \<client-id\> \].

receive:
: a grant covering \[ \<app\>..., "\_dc" \].

A server SHOULD offer to bind client-id to the token subject and reject a
client whose subject differs, to prevent sender spoofing. The server SHOULD run
the application's own connection authorization for each client, so that a
channel client is authorized like any other client of that application.

# Relationship to Other Work

{{MOCHA-CHAT}} defines chat over MOQT with a per-device track, causal ordering,
compression, and roster. It is a complete messaging application with its own
namespace; this document is a general channel primitive and does not compete
with it. A MOCHA deployment could run on top of a labeled channel.

{{MOQ-SOCKET}} builds point-to-point byte streams over MOQT. Its model is
one-to-one and ordered; the model here is many-to-many, message-oriented, and
may be lossy.

The DataChannel {{RFC8831}} and DCEP {{RFC8832}} define the WebRTC behavior to
which this document maps. {{MOQMI}} defines the text extension used to tag text
objects.

\[OPEN\] Should this live as an application profile in the MOQ working group,
in the WebRTC working groups as an interworking note, or remain an individual
Informational document?

# Security Considerations

Relays and the hub see message plaintext. Applications needing confidentiality
or sender authenticity beyond transport security MUST encrypt and sign end to
end; the hub routes opaque binary objects unchanged.

The shared hub track means every authorized subscriber sees every message on a
label, including messages from clients it does not know. Authorization is by
namespace prefix, so a deployment that needs per-room confidentiality MUST use
a distinct application path per room and not rely on labels.

A client can send at the publish rate it is allowed. A server SHOULD bound its
ingest queue and drop, rather than buffer without limit, when the application's
fan-out is slower than ingest.

Sender names in the payload can be forged unless the server overrides them
({{sender}}). Servers MUST NOT use a payload-supplied senderName for access
decisions.

# IANA Considerations

This document has no IANA actions. The reserved namespace component "\_dc" is a
convention within an application's namespace.

\[OPEN\] Whether a registry for reserved leading or marker namespace
components is wanted.

--- back

# Acknowledgments
{:numbered="false"}

TODO acknowledge.
