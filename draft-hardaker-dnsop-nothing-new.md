---
###
title: "Support for nothing-new notifications in the DNS"
abbrev: "Nothing-new in the DNS"
category: std
docname: draft-hardaker-dnsop-nothing-new-latest
submissiontype: IETF
consensus: true
v: 3
area: "Operations and Management"
workgroup: "Domain Name System Operations"
keyword:
 - DNS
 - DNSSEC
venue:
  group: "Domain Name System Operations"
  type: "Working Group"
  mail: "dnsop@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/dnsop/"
  github: "https://github.com/hardaker/draft-hardaker-dnsop-nothing-new"

author:
  -
    fullname: Wes Hardaker
    organization: Google, Inc.
    email: ietf@hardakers.net

normative:
  RFC1035:
  RFC6891: # EDNS0
  RFC2181: # updated TC guidelines

informative:
  BCP237:  # DNSSEC
  RFC7858: # DNS over TLS
  RFC8484: # DNS over HTTPS
  RFC8767: # serve stale
  RFC9199: # large scale dns operators guidelines
  RFC9250: # DNS over QUIC

--- abstract

The DNS protocol has increasingly needed to carry larger records than
it was originally designed to carry.  This has resulted in performance
impacts due to both the size increases and requiring TCP instead of
only UDP.  Of particular note is the expected large increase in
records relating to post-quantum signing algorithms.  To help
mitigate, but not entirely prevent, these impacts, this document
proposes a new "nothing new" (NN) flag that augments the existing
Truncation (TC) flag that provides better guidance on when a complete
data refresh is required.  The net effect of this technique will be
reduced bandwidth and latency for both today's and future DNSSEC
deployments.

--- middle

# Introduction

The DNS protocol has increasingly needed to carry larger records than
it was originally designed to carry.  This has resulted in performance
impacts due to both the size increases and requiring TCP instead of
only UDP.  Of particular note is the expected large increase in
records relating to post-quantum signing algorithms.  To help
mitigate, but not entirely prevent, these impacts, this document
proposes a new "nothing new" (NN) flag that augments the existing
Truncation (TC) flag that provides better guidance on when a complete
data refresh is required.  The net effect of this technique will be
reduced bandwidth and latency for both today's and future DNSSEC
deployments.

## Background Problem and Solution Spaces

With the increase in size requirements being transmitted over DNS, we
have but a few options to address the need for large RRsets and/or
mitigate the burden on authoritative servers. These are at least some
of the options available:

1. Encourage DNS clients to switch to TCP for requests or other
   streaming transports which are known to generate large
   responses. Especially those performing DNSSEC (DO bit) queries.

2. Investigate and deploy DNSSEC signing algorithms that minimize the
   packet size impacts. This has already shown benefits today with the
   recent shift in deployments to elliptic curve based algorithms in
   DNSSEC.  PQC algorithms, however, will be significantly larger even
   if we standardize on an PQC algorithms with the smallest key and
   signature sizes.

3. Reduce the need for frequently sending large responses in the first
   place. The most obvious solution is to increase TTL values which
   has been shown to benefit both bandwidth and DDoS resiliency
   {{RFC9199}}.  However, this may not always be operationally viable
   and DNS data will need to be resent even when it is otherwise
   unchanged.

This draft creates an additional mechanism to solve #3 via further
reducing the quantity of large packets that need to be sent by adding
a new signal to be used in combination with existing truncated
(TC-bit) responses. Specifically, with the NN flag and a new EDNS0
option, DNS servers can indicate that no changes have been made to DNS
records that require a client to refetch the entire RRset(s) again if the
client still has validatable signatures for existing cached data.

## Technique Overview

Currently, the truncation guidance in {{RFC1035}} is minimal at best
and was thus later updated in {{RFC2181}}. {{RFC2181}} gives explicit
guidance to the client to always requery when the TC bit is set:

> When a DNS client receives a reply with TC set, it should ignore
> that response, and query again, using a mechanism, such as a TCP
> connection, that will permit larger replies.

This document proposes an update to that guidance through the creation
of the new Nothing New (NN) flag.  The purpose of this flag is simple:
a signal from server to client that past cached data may be reused,
rather than requiring a refetched over another protocol.

This allows for significant cost savings in terms of both bandwidth
and latency.  This is especially true when much larger packet sizes
are in use, such as the increasing size of DNSSEC records associated
with PQC algorithms.

# Conventions and Definitions {#definitions}

{::boilerplate bcp14-tagged}

## Additional terminology used in this docuemnt

Stream transport
: Generically refers to any DNS transport protocol that is not subject
  to the packet size limitations like UDP is.  This includes DNS over
  TCP and more recent protocols like DNS over TLS {{RFC7858}}, DNS
  over HTTPS {{RFC8484}} and DNS over QUIC {{RFC9250}}.

Entire RRsets
: When transmitting DNS Resource Records a complete set would match
  those that are signed by DNSSEC {{BCP237}}.  Because this
  specification, at times, needs to verify complete record sets,
  "entire RRsets" will be used when only partially transmitted RRsets
  are not acceptable.  For example, when there are 4 AAAA addresses
  associated with a CLASS/QNAME/QTYPE combination then when this
  specification states the "entire RRset" must be transmitted, then
  all 4 are required to be included.

# Usage

At a high level, NN-enabled DNS clients will send a query with the NN
bit set.  When DNS servers need to respond with truncated queries,
they can choose to include any RRsets that will fit and set the NN bit
to indicate other records may be used from the cache.  Specifically,
this allows clients to perform DNSSEC validation using cached DS
records, DNSKEYs, and RRSIGs.  Section {{client}} discusses DNS client
usage and Section {{server}} discusses DNS server usage in greater
detail.

The trustability of this (unsigned) signal is discussed in
{{security}}.

## Usage by DNS Clients {#client}

A client SHOULD determine if the answer to its query is already
cached, as it normally would.  This specification indicates when
cached, but expired, RRset data may be reused via the use of the NN
bit.  When the needed RRset data is not cached at all, a DNS client
SHOULD NOT set the NN bit when sending a query for these unknown
records.

### Sending NN requests

When cached but expired data is available for potential reuse, a
client supporting this specification MUST set the NN bit when sending
a DNS request to the parent over a transport with limited packet sizes
(e.g. UDP).  A client SHOULD NOT set the NN bit when transmitting DNS
requests over a streaming transport (e.g. TCP or TLS).  A client MUST
NOT set the NN bit when it does not have cached data relating to the
potential request's CLASS/QNAME/QTYPE.

### Processing NN responses

When the DNS client receives a response containing both the TC and NN
bits set it MAY reuse the cached data instead of
requerying over a streaming transport (e.g. TCP) when the following
conditions are met:

- The cached RRsets exactly match any RRsets included within the
  response's ANSWER section (even if the cached data's TTL timers have
  expired).
- The cached RRsets remain DNSSEC valid (i.e. the associated RRSIGs
  have not expired).

If these conditions are not met the cached data and the response data
MUST NOT be used and refetching of the data over a streaming transport
is required.

If these conditions are met, a DNS client SHOULD also reset the TTL
timer for the cached data to the original value indicated by the
associated RRSIG.

A flow diagram for this process is as follows:

~~~
                   +-------------------+
                   |     Response      |
                   |     Received      |
                   +-------------------+
                     |
                     |
                     v
    +------+  No   +-------------------+
    | Done | <---- |      TC set?      |
    +------+       +-------------------+
                     |
                     | Yes
                     v
                   +-------------------+       +-------------------+
                   |                   |       |      Requery      |
                   |      NN set?      |  No   |       over        |
                   |                   | ----> |     streaming     |
                   +-------------------+       +-------------------+
                     |                           ^      ^      ^
                     | Yes                       | No   | No   | No
                     v                           |      |      |
                   +-------------------+         |      |      |
                   |      Cached       |         |      |      |
                   |       data?       | --------+      |      |
                   +-------------------+                |      |
                     |                                  |      |
                     | Yes                              |      |
                     v                                  |      |
                   +-------------------+                |      |
                   |       Data        |                |      |
                   |     Matches?      | ---------------+      |
                   +-------------------+                       |
                     |                                         |
                     | Yes                                     |
                     v                                         |
                   +-------------------+                       |
                   |      DNSSEC       |                       |
                   |      Valid?       | ----------------------+
                   +-------------------+
                     |
                     | Yes
                     v
                   +-------------------+
                   | Reuse Cached Data |
                   +-------------------+
~~~

Note: a DNS client MAY choose to cache multiple RRsets per
CLASS/QNAME/QTYPE to allow for reuse of any matching set returned by a
DNS server.  Clients doing so MUST still validate the resulting records.

## Usage by DNS servers {#server}

When a DNS server (authoratative or recursive resolver) supports this
specification and receives a request with the NN-bit set that would
also normally cause the server to set the TC bit in the response, then
it SHOULD set the NN bit in a response created following the
guidelines below.  The server following these guidelines MUST fit
these records within a response conforming to the Requestor's UDP
Payload Size size ({{RFC6891}} Section 6.2.3).

1. If the DNS server is able to return an entire RRset matching the
   requested CLASS/QNAME/QTYPE in the ANSWER section, it SHOULD so.

2. If the DNS server is able to return entire RRsets for additional
   records in the ANSWER section, such as corresponding CNAME target
   record information, it SHOULD do so.

3. The DNS server MAY include any additional records it can in the
   response's AUTHORITY or ADDITIONAL section in addition to the EDNS0
   record.

4. The DNS server SHOULD NOT include RRSIGs for any of the records
   added in the previous steps.

DNS servers MAY implement additional implementation specific features
and logic to determine when to return NN enabled responses.  When the
NN bit is not going to be set in a response to the client, the server
MUST NOT follow any of these guidelines and MUST behave as if the
server did not support this specification for this response.

# Discussion: Include an EDNS0 option for missing RRtypes?

One potential addition could be the inclusion of a EDNS0 option that
lists all the RRTYPEs that were not included in the response and
associated with the query name.  Or even name/type pairings.

## An option just listing RRTYPEs

~~~
                                                1   1   1   1   1   1
        0   1   2   3   4   5   6   7   8   9   0   1   2   3   4   5
      +---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+
   0: |                            OPTION-CODE                        |
      +---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+
   2: |                           OPTION-LENGTH                       |
      +---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+
   4: | RRTYPE 1                                                      |
      +---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+
  10: / ...                                                           /
      +---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+
~~~

## An option listing RRTYPEs for a name

The implications of CNAMEs and other records may mean that other named
data may have been left out as well, besides the base name.  Thus,
potentially if we're going to perform a "missing" signal, we might
want to include a EDNS0 record containing other names and their types:

~~~
                                                1   1   1   1   1   1
        0   1   2   3   4   5   6   7   8   9   0   1   2   3   4   5
      +---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+
   0: |                            OPTION-CODE                        |
      +---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+
   2: |                           OPTION-LENGTH                       |
      +---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+
   4: | NAME_LEN                                                      |
      +---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+
   6: | NAME                                                          |
      +---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+
  10: / ...                                                           /
      +---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+
   4: | RRTYPE 1                                                      |
      +---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+
  10: / ...                                                           /
      +---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+
~~~


# Discussion: the LARGE Resource Record {#LARGE}

This section contains information about my original idea of allowing
for another record to indicate a "version" of the data being
requested.  This could still be included, if desired.  I suspect it
adds more complexity than it's worth.

The LARGE Resource Record is a data freshness hint to DNS resolvers
about the freshness of the authoritative data to compare against the
client's cache.

The RR contains the following fields:

- IDENTIFIER: A 16-bit identifier number field that must be unique within the
  signature lifetime of the data it represents.  Resolvers can use
  this information to determine if the record they have available
  matches the value not sent by the upstream server.

The name of this record MUST match the name of the record being
requested in the query.

This NN flag SHOULD be accompanied with a LARGE ({{LARGE}}) Resource
Record as well.  If the DNSSEC signature on the LARGE RR can fit
within the response, it MUST be included.  If the DNSSEC signature on
the LARGE RR cannot fit within the response, the LARGE RR SHOULD be
sent without it.

## Sub-Discussion Selecting identifier numbers

The identifier field MUST be selected from a unique set of values that
will not duplicate during the lifetime of the DNSSEC signatures
period.  Authoritative servers which auto-generate this field can use
various forms of mechanisms, such as cryptographic hashes, incremental
identifier numbers, carefully constructed timestamps, fields and values
from the data that it represents, as long as the uniqueness constraint
is properly observed.

The SOA identifier number of the zone SHOULD NOT be used as LARGE record
identifier numbers unless it is expected that all records in a zone are
likely to change at the same time the SOA is ever changed.  EG, highly
dynamic zones will have their SOA changing so frequently that it is
pointless to use them to indicate changes relating to otherwise fairly
static records, like DNSKEYs.

Note: LARGE records and their identifier numbers need only be generated
and track for records which are expected to generate truncated
responses.

## Sub-Discussion: Alternative LARGE formats

Could be a TXT style record with the more modern key=value syntax, at
the cost of a size increase.

## Sub-Discussion: Alternative LARGE record placement

This could be done with an underbar label instead, with something like
a _large.example.com record instead.  (this is more difficult than it
sounds and probably won't work well in practice)

## Sub-Discussion: Signaling to the parent with a LARGE record

Another option is to actually have the resolver send a signal to the
parent about its cache using an embedded LARGE record within an EDNS0
packet so that the parent knows whether or not something is new.

Because the NN feature is only expected to be used in a truncated
response, it does not help the authoritative server know the identifier
number that the client last saw. Specifically, the authoritative
server will have to return a truncated response (and a LARGE record
anyway). Thus, instead we place the burden on the resolver to figure
out whether it needs to request the entire RRset (over TCP) or
not.

# Security Considerations {#security}

DNSSEC signed RRsets are subject to two different timers.  The DNS
record's TTL is frequently shorter lived (on the order of minutes to
hours) and indicate to clients how frequently they should requery for
given CLASS/QNAME/QTYPE triplets to determine if the records have
changed.

DNSSEC's RRSIG Inception and Expiration fields provide the frequently
longer time window (on the order of days to weeks) in which the domain
owner defines how long records may be reused at all.  These were not
originally designed to indicate cache validity, but rather were
created as an anti-replay protection mechanism.  This document, and
the "Serving Stale Data to Improve DNS Resiliency" specification
before it ({{RFC8767}}) extend this window to allow for reuse when
RRsets are otherwise not available.  These specifications still adhere
to the domain owners notion of safe value reuse even though the data
itself may not have come from requeries.

This specification uses an EDNS0 flag to signal when a client is
willing to reuse cached data, and when a server is ok with the client
doing so.  The EDNS0 resource record, however, is unsigned and thus
subject to modification when not sent over a secure transport.

This document merely provides a specification for DNS servers to
signal that they support their client's reuse of cached, but expired
DNS data.

Consider the following scenarios under which a machine-in-the-middle
(MiM) can modify packets:

- A MiM can set the NN bit to true when it was false: if the TC bit is
  unmodified, at worst case this will cause the resolver to refetch
  over a streaming transport.  If the TC bit is modified to a zero,
  then a validating resolver will follow the same logic it does when
  it has incomplete information.

- A MiM can set the NN bit to false when it was true: if the TC bit is
  unmodified (left as true), then the resolver will at worst refetch
  all data over a streaming transport, as if this specification did
  not exist.  If the TC bit is modified to false as well, a validating
  resolver will again have incomplete information and follow its
  normal validation procedures to prove this.
  
A resolver can be tricked by a MiM into to using stale data by simply
dropping queries, triggering {{RFC8767}} or by setting the NN bit in
the response so the resolver falls back to its stale cache.  At most,
with this proposal and a MiM able to modify packets, validating DNS
clients will end up using old data, which is already the case, albeit
faster than waiting for a timeout.

Note: A non-validating resolver is already subject to many styles of
spoofing and modification (including modification of the data itself),
and remains in the same state of vulnerability regardless of bit
modifications.

# IANA Considerations

TBD

--- back

# Acknowledgments
{:numbered="false"}

The bad-idea fairy contributed greatly to the ideas behind this document.

Joe Ably and Peter Thomassen had constructive advice to offer, even
though he may not actually agree with the bad ideas in this document.

Others: TBD

