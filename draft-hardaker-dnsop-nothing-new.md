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
  RFC8767: # serve stale
  RFC9199: # large scale dns operators guidelines

--- abstract

The DNS protocol has increasingly needed to carry larger records than
it was originally designed to carry.  This has resulted in performance
impacts due to both the size increases and requiring TCP instead of
only UDP.  Of particular note is the expected large increase in
records relating to post-quantum signing algorithms.  To help
mitigate, but not entirely prevent, these impacts, this document
proposes a new "nothing new" (NN) flag that augments the existing
Truncation (TC) flag for providing better guidance on when a complete
data refresh is required.

--- middle

# Introduction

(Ed: this is very much a work in progress and is not a fully specified
specification at this point, and as such is not implementable.  It is
designed to promote thought and discussion about how to handle large
requests within the DNS using new mechanisms.)

## Background and Problem Statement

The DNS protocol has increasingly needed to carry larger records than
it was originally designed to carry.  This has resulted in performance
impacts due to both the size increases and requiring TCP instead of
only UDP.  Of particular note is the expected large increase in
records relating to post-quantum signing algorithms.  To help
mitigate, but not entirely prevent, these impacts, this document
proposes a new "nothing new" (NN) flag that augments the existing
Truncation (TC) flag for providing better guidance on when a complete
data refresh is required.

With the increase in size requirements being transmitted over DNS, we
have but a few options to address the need for large RRsets and/or
mitigate the burden on authoritative servers. These are at least some
of the options available:

1. Encourage the switch to TCP for requests which are known to
   generate large responses. Especially those performing DNSSEC (DO
   bit) queries.

2. Investigate and deploy DNSSEC signing algorithms and deploy that
   minimize the packet size impacts. We have already done this
   recently, to some extent, with the shift to elliptic curve based
   algorithms in DNSSEC

   But PQC algorithms will be significantly larger, even if we
   standardize on an algorithms with the smallest PQC key and
   signature sizes.

3. Reduce the need for frequently sending large responses in the first
   place. The most obvious solution to this is to increase TTL values
   since that has already been shown to have other benefits
   {{RFC9199}}.  However, this may not be operationally viable and
   data will need to be resent even when it is otherwise unchanged.

This draft creates an additional mechanism to solve #3 by further
reducing the quantity of large packets that need to be sent by adding
a new signal to be used in combination with existing truncated
(TC-bit) responses. Specifically, with the NN flag and a new EDNS0
option, servers can indicate that no changes have been made to DNS
records that will require a client to refetch the entire RRset again
if the client still has validatable signatures for existing cached
data.

## Technique Overview

Currently, the truncation guidance in {{RFC1035}} is minimal at best
and was thus later updated in {{RFC2181}}, which gives explicit
guidance to the client to always requery when the TC bit is set:

``` text
                             When a DNS client receives a reply with TC
   set, it should ignore that response, and query again, using a
   mechanism, such as a TCP connection, that will permit larger replies.
```

This document proposes an update to that guidance through the creation
of the new Nothing New (NN) flag.  The purpose of this flag is simple:
a signal from server to client that past cached data may be reused,
rather than requiring a refetched over another protocol.

This allows for significant cost savings in terms of both bandwidth
and transmission time.  Especially when much larger packet sizes are
in use, such as the increasing size of DNSSEC records associated with
PQC algorithms.

# Conventions and Definitions {#definitions}

{::boilerplate bcp14-tagged}

# Usage

At a high level, DNS clients will send a query with the NN bit set.
When DNS servers need to respond with truncated queries, they can
choose to include any RRsets that will fit and set the NN bit to
indicate other records may be used from the cache.  Specifically, this
allows clients to perform DNSSEC validation using cached DS records,
DNSKEYs, and RRSIGs.  Section {{client}} discusses DNS client usage
and Section {{server}} discusses DNS server usage in greater detail.

The trustability of this (unsigned) signal is discussed in
{{security}}.

## Client usage {#client}

A client SHOULD determine if the answer to its query is already
cached, as it normally would.  When not cached, a DNS client SHOULD
NOT set the NN bit when sending a query for unknown records.

### Sending NN requests

When cached but expired data is available for potential reuse, a
client supporting this specification MUST set the NN bit when sending
a DNS request to the parent over a transport with limited packet sizes
(e.g. UDP).  A client SHOULD NOT set the NN bit when transmitting DNS
requests over a streaming transport (e.g. TCP or TLS).

### Processing NN responses

When the DNS client receives a response containing both the TC and NN
bits set it MAY reuse the cached data instead of
requerying over a streaming protocol (e.g. TCP) when the following
conditions are met:

- The cached RRsets match any RRsets included within the response.  If
  any RRsets included in the response do not match in their entirety,
  the cached data and the response data MUST NOT be used.
- The cached RRsets remain DNSSEC valid (i.e. the associated RRSIGs
  have not expired).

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

## Authoritative Servers {#server}

When an authoritative server supports this specification and receives
a request that would normally cause it to set the TC bit, it MAY set
the NN bit and response with only a partial answer, following the
procedures below.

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

## Selecting identifier numbers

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

Obviously, using unsigned data to decide whether or not to retrieve
signed data is a security concern. Having said that, there are already
other specifications that show how to old data when the parental
server cannot be contacted ({{RFC8767}}).

This document merely provides a specification for the parental agent
to deliberately say "nothing new". If there is a machine in the middle
spoofing this signal, it already has an attack vector to cause a
resolver to use stale data by simply dropping query or response so the
resolver falls back to its stale cache.  At most, with this proposal
clients will end up using old data, which is already the case, albeit
faster than waiting for a timeout.

# IANA Considerations

TBD

--- back

# Acknowledgments
{:numbered="false"}

The bad-idea fairy contributed greatly to the ideas behind this document.

Joe Ably and Peter Thomassen had constructive advice to offer, even
though he may not actually agree with the bad ideas in this document.

TBD

