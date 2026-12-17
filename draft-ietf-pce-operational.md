---
title: "PCEP Implementation Considerations"
abbrev: "PCEP-IMPL-CONSID"
category: info

docname: draft-ietf-pce-operational-latest
submissiontype: IETF
number:
date: {DATE}
consensus: true
v: 3
area: ""
workgroup: "Path Computation Element"

author:
 -
    fullname: Mike Koldychev
    organization: Ciena Corporation
    email: mkoldych@proton.me
 -
    fullname: Siva Sivabalan
    organization: Ciena Corporation
    email: ssivabal@ciena.com
 -
    fullname: Shuping Peng
    organization: Huawei Technologies
    email: pengshuping@huawei.com
 -
    fullname: Diego Achaval
    organization: Nokia
    email: diego.achaval@nokia.com
 -
    fullname: Hari Kotni
    organization: Juniper Networks, Inc
    email: hkotni@juniper.net
 -
    fullname: Andrew Stone
    organization: Nokia
    email: andrew.stone@nokia.com

normative:
    RFC8231:
    RFC8697:
    RFC3209:
    RFC5440:
    RFC8281:
    RFC4655:

informative:
    RFC8733:


--- abstract

This document provides implementation considerations and informational
clarifications for the Path Computation Element Communication Protocol
(PCEP), compiled from interoperability exercises. This document does not 
update or revise any PCEP specifications, instead it provides additional 
informational guidance to aid in the consistent interpretation of those documents.


--- middle

# Introduction

During interoperability exercises involving the Path Computation Element
Communication Protocol (PCEP) specifications [RFC5440], [RFC8231],
[RFC8281], [RFC8697], [RFC8733], and [RFC3209], implementers had to adjust
their behavior in order to interoperate. This document
captures implementation considerations and illustrative examples to aid
consistent interpretation of those specifications.

This document does not make any updates or revisions to any PCEP
specifications and defines no new protocol mechanisms or normative
requirements. Where genuine gaps or changes to PCEP protocol rules are
needed, they are addressed in Standards Track documents that formally
update the relevant RFCs.


# Terminology

The following terminology is used in this document:

PCC:  Path Computation Client [RFC4655].

PCE:  Path Computation Element [RFC4655].

PCEP:  Path Computation Element Communication Protocol [RFC5440].

MBB:  Make-Before-Break.  A procedure during which the head-end of a
traffic-engineered path wishes to move traffic to a new path
without losing any traffic, by first "making" a new path and then
"breaking" the old path (see [RFC3209]).

Association parameters:  As described in [RFC8697], the combination
of the mandatory fields Association type, Association ID and
Association Source in the ASSOCIATION object uniquely identify the
association group.  If the optional TLVs - Global Association
Source or Extended Association ID are included, then they are
included in combination with mandatory fields to uniquely identify
the association group.

Association information:  As described in [RFC8697], the ASSOCIATION
object could also include other optional TLVs based on the
association types, that provides 'information' related to the
association type.

ERO: Explicit Route Object is the path of the LSP encoded into a PCEP object.
This document distinguishes three cases for the ERO object, because an
absent ERO and an empty ERO are not equivalent:

* An absent ERO object, i.e., one not included in the message at all.
* An empty ERO object, i.e., one that is present but carries no
  subobjects, is represented with the notation "ERO={}".
* An ERO object containing a given sequence of subobjects is
  represented as "ERO={A}".

PCRPT-LSP-DB: PCEP Reported Label Switched Path Database. A logical datastore
that captures the reported state of Label Switched Paths (LSPs), organized as
Tunnels and their LSPs. Each PCEP speaker maintains
its own local copy, populated from PCRpt messages. On a PCE, the PCRPT-LSP-DB
holds the state reported by all PCCs that report to that PCE. On a PCC, it holds
the state for the LSPs for which that PCC is the head-end. This term is not
defined in the PCE architecture; however, it is used in this document to describe
how a PCEP speaker maintains LSP-related state reported via PCRpt messages.

EXTENDED-LSP-DB: Extended Label Switched Path Database. A single, optional,
implementation-specific logical datastore that holds entries for multiple LSPs,
keyed using the same identifiers as the PCRPT-LSP-DB. It is not required by a
conforming PCEP implementation. It is typically maintained on the PCE to hold
additional attributes such as desired (intended) state, telemetry data, operator
configuration, and other information not defined within IETF PCE working group
documents; a PCC may maintain an equivalent datastore where useful. This term is
not defined in the PCE architecture and is used in this document only to refer to
this conceptual datastore.

PCE-ASSO-DB: PCEP Association Database. A logical datastore that captures
PCEP Association membership, populated by PCRpt messages and/or by configuration
on the PCE. This term is not defined in the PCE architecture; it is used in this
document to describe how a PCE maintains Association state. See the PCEP
Association Database section.

PLSP-ID (Path LSP Identifier): Introduced in [RFC8231]. A unique identifier used in PCEP to
distinguish a specific LSP between a PCC and a PCE which is constant for the lifetime of
a PCEP session.

# PCEP LSP Database

This document uses the concept of the PCRPT-LSP-DB, a database of actual LSP
state in the network, to illustrate the internal state of PCEP speakers in
response to PCRpt messages.

Note that the term "LSP", which stands for "Label Switched Path", if
taken too literally, would restrict the discussion to the MPLS dataplane
only. In this document, the term "LSP" is applied to non-MPLS paths as well,
to avoid renaming the term.

## Structure

The distinction between Tunnels and LSPs in the PCRPT-LSP-DB is essential for accurately
modeling state information in PCEP, including procedures such as make-before-break,
and for maintaining consistent state management across PCEP speakers.

The PCRPT-LSP-DB contains two types of information: LSPs and Tunnels. An LSP is identified
by the LSP-IDENTIFIERS TLV ([RFC8231], Section 7.3.1), while a Tunnel is identified by the
PLSP-ID in the LSP object ([RFC8231], Section 7.3) and/or the SYMBOLIC-PATH-NAME TLV
([RFC8231], Section 7.3.2).

A Tunnel in PCEP does not necessarily map one-to-one to a single tunnel
construct on the router. A tunnel into which a client inserts traffic may
be supported by one or more underlying transport paths.
For example, the working and protect paths of
a single tunnel interface on the router are represented in PCEP as two
different Tunnels with different PLSP-IDs.

An LSP can be viewed as an instance of a Tunnel. In steady state,
a Tunnel typically has a single LSP; however, during make-before-break
procedures ([RFC3209], Section 2.5), multiple LSPs may exist simultaneously
to represent both the new and old instances during the transition ([RFC8231],
Sections 6.2 and 7.3.1).

## Synchronization

Since the PCRPT-LSP-DB contains PCEP-specific information such as PLSP-IDs,
which remain constant for the duration of a PCEP session ([RFC8231], Section 7.3),
both the PCE and PCC maintain their own local copies of the PCRPT-LSP-DB.
The PCE PCRPT-LSP-DB is only modified by PCRpt messages ([RFC8231], Section 6.1);
no other PCEP message may modify the PCE PCRPT-LSP-DB.  The PCC PCRPT-LSP-DB is
built from actual forwarding state that the PCC has installed.  The PCC uses PCRpt
messages to synchronize its local PCRPT-LSP-DB to the PCE ([RFC8231], Section 5.6).

The PCE is intended to act based on the most recent state available in the PCRPT-LSP-DB,
which represents the reported state of Label Switched Paths (LSPs) in the network. This
does not preclude the PCE from leveraging information obtained outside the PCRPT-LSP-DB.
For example, implementation-specific mechanisms may be used to collect traffic statistics
that can be considered during path computation. Such additional information, including
desired (intended) state, telemetry, and operator configuration, is not part of the
PCRPT-LSP-DB itself and may instead be held in the separate, optional EXTENDED-LSP-DB
described in the Terminology section.

The PCRPT-LSP-DB reflects the reported state of LSPs and does not imply alignment with the
desired state. It also does not necessarily reflect the live state of the network, because
there are two convergence windows during which the databases can lag the network:

* The network state has changed, but the PCC has not yet updated its own PCRPT-LSP-DB.
* The PCC has updated its PCRPT-LSP-DB, but the PCRpt carrying that change has not yet
  been received and processed by the PCE.

For example, in the case of a PCE-initiated LSP, a change in the LSP configuration made by
an operator represents a modification to the desired state. However, the actual state does
not change until the PCE sends a PCInitiate ([RFC8281], Section 5.3) or PCUpd ([RFC8231],
Section 6.2) message to the PCC. Upon receipt of such a
message, the PCC may act on the request, update its local PCRPT-LSP-DB, and generate a PCRpt
message to inform the PCE of the change. The PCE then updates its own PCRPT-LSP-DB accordingly.
Once this exchange is complete, the PCRPT-LSP-DBs on both the PCC and the PCE are synchronized.

## Make before Break (MBB)

Due to variations in how different implementations interpret or handle MBB
procedures ([RFC3209], Section 2.5; [RFC8231], Sections 6.2, 7.3, and 7.3.1),
sometimes resulting in incorrect message processing or misinterpretation,
the following section provides illustrative examples to clarify expected
MBB behavior.

### Successful MBB

Below is an example of performing MBB to switch a Tunnel from one
path to another. The path encoded into the ERO object
is represented as ERO={A} and ERO={B}.

PCC has an existing LSP in UP state, with LSP-ID=2.  PCC sends
PCRpt(R-FLAG=0, PLSP-ID=100, LSP-ID=2, ERO={A}, OPER-FLAG=UP).

~~~
+---------------------------------------------------------------+
| TUNNEL          | LSP                                         |
+-----------------+---------------------------------------------+
| PLSP-ID=100     | LSP-ID=2, ERO={A}, OPER=UP                  |
+---------------------------------------------------------------+

                Figure 1: Content of PCRPT-LSP-DB
~~~

The resulting content of the PCRPT-LSP-DB is shown in Figure 1.

PCC initiates the MBB procedure by creating a new LSP with LSP-ID=3.
It does not matter what triggered the creation of the new LSP, it
could have been due to a new path received via PCUpd (if the given
Tunnel is delegated), or it could have been local computation on the
PCC (if the Tunnel is locally computed on the PCC), or it could have
been a change in configuration on the PCC (if the Tunnel's path is
explicitly configured on the PCC).  It is important to emphasize that
the procedure for updating the PCRPT-LSP-DB is common, regardless of the
trigger that caused the change.

PCC sends PCRpt(R-FLAG=0, PLSP-ID=100, LSP-ID=3, ERO={B}, OPER-
FLAG=UP).

~~~
+---------------------------------------------------------------+
| TUNNEL          | LSP                                         |
+-----------------+---------------------------------------------+
| PLSP-ID=100     | LSP-ID=2, ERO={A}, OPER=UP                  |
|                 | LSP-ID=3, ERO={B}, OPER=UP                  |
+---------------------------------------------------------------+

                Figure 2: Content of PCRPT-LSP-DB
~~~

Both LSPs now exist simultaneously, as shown in Figure 2.

After traffic has successfully switched to the new LSP, the PCC
cleans up the old LSP.  PCC sends PCRpt(R-FLAG=1, PLSP-ID=100, LSP-
ID=2).

~~~
+---------------------------------------------------------------+
| TUNNEL          | LSP                                         |
+-----------------+---------------------------------------------+
| PLSP-ID=100     | LSP-ID=3, ERO={B}, OPER=UP                  |
+---------------------------------------------------------------+

                Figure 3: Content of PCRPT-LSP-DB
~~~

Only the new LSP remains, as shown in Figure 3.

### Aborted MBB

The MBB process can abort when the newly created LSP is destroyed
before it is installed as traffic carrying.  This scenario is
described below.

PCC has an existing LSP in UP state, with LSP-ID=2.  PCC sends
PCRpt(R-FLAG=0, OPER-FLAG=UP, PLSP-ID=100, LSP-ID=2).

~~~
+---------------------------------------------------------------+
| TUNNEL          | LSP                                         |
+-----------------+---------------------------------------------+
| PLSP-ID=100     | LSP-ID=2, OPER=UP                           |
+---------------------------------------------------------------+

                Figure 4: Content of PCRPT-LSP-DB
~~~

The initial content of the PCRPT-LSP-DB is shown in Figure 4.

MBB procedure is initiated, a new LSP is created with LSP-ID=3.  LSP
is currently being established, so its oper state is DOWN.  PCC sends
PCRpt(R-FLAG=0, OPER-FLAG=DOWN, PLSP-ID=100, LSP-ID=3).

~~~
+---------------------------------------------------------------+
| TUNNEL          | LSP                                         |
+-----------------+---------------------------------------------+
| PLSP-ID=100     | LSP-ID=2, OPER=UP                           |
|                 | LSP-ID=3, OPER=DOWN                         |
+---------------------------------------------------------------+

                Figure 5: Content of PCRPT-LSP-DB
~~~

The new LSP is being established while the old LSP remains UP, as shown
in Figure 5.

MBB procedure is aborted.  PCC sends PCRpt(R-FLAG=1, PLSP-ID=100,
LSP-ID=3).

~~~
+---------------------------------------------------------------+
| TUNNEL          | LSP                                         |
+-----------------+---------------------------------------------+
| PLSP-ID=100     | LSP-ID=2, OPER=UP                           |
+---------------------------------------------------------------+

                Figure 6: Content of PCRPT-LSP-DB
~~~

The new LSP has been removed and only the original LSP remains, as shown
in Figure 6.

# PCEP Association Database

A PCEP Association is the instantiation of a group containing at least one LSP
([RFC8697]).

The PCE-ASSO-DB is populated by PCRpt messages and/or via
configuration on the PCE itself ([RFC8697], Sections 6.3.1 and 6.4).
An Association is identified by the Association Parameters ([RFC8697],
Section 6.1.4). As the Association Parameters contain many fields,
all fields are grouped into a single value for convenience.
The notation ASSO_PARAM=A and ASSO_PARAM=B is used to refer to
different PCEP Associations: A and B, respectively.

The message parameter notation used in the examples below (for example,
R-FLAG, OPER-FLAG, ASSO_R_FLAG, and ASSO_PARAM) refers to the
corresponding flags and fields of the LSP and ASSOCIATION objects
defined in [RFC8231] (Section 7.3) and [RFC8697] (Section 6.1).

## LSPs in same Association

The following example illustrates how LSPs join the same Association.

The PCC creates the first LSP.  The PCC sends PCRpt(R-FLAG=0, PLSP-ID=100,
LSP-ID=1, ASSO_PARAM=A, ASSO_R_FLAG=0).

~~~
+---------------------------------------------------------------+
| ASSO            | LSP                                         |
+-----------------+---------------------------------------------+
| ASSO_PARAM=A    | PLSP-ID=100, LSP-ID=1                       |
+---------------------------------------------------------------+

                Figure 7: Content of PCE-ASSO-DB
~~~

The resulting content of the PCE-ASSO-DB is shown in Figure 7.

The PCC creates the second LSP.  The PCC sends PCRpt(R-FLAG=0, PLSP-ID=200,
LSP-ID=1, ASSO_PARAM=A, ASSO_R_FLAG=0).

~~~
+---------------------------------------------------------------+
| ASSO            | LSP                                         |
+-----------------+---------------------------------------------+
| ASSO_PARAM=A    | PLSP-ID=100, LSP-ID=1                       |
|                 | PLSP-ID=200, LSP-ID=1                       |
+---------------------------------------------------------------+

                Figure 8: Content of PCE-ASSO-DB
~~~

Both LSPs are now members of the same Association, as shown in Figure 8.

The PCC updates the first LSP. As [RFC8697], Section 6.3.1 indicates,
subsequent PCRpt messages should include only the associations that are
being modified or removed.
Therefore it is optional whether to send the
ASSOCIATION object in this PCRpt, since the LSP is already in the
Association.  The PCC sends PCRpt(R-FLAG=0, PLSP-ID=100, LSP-ID=1).  The
content of the PCE-ASSO-DB is unchanged.  Note that the PCC sends the
ASSOCIATION object in the first PCRpt during SYNC state, even if it
has already issued a PCRpt with the association object sometime in
the past with this PCE.  The synchronization steps outlined in
[RFC8697], Section 6.3.1 (and [RFC8231], Section 5.6) are to be followed.

~~~
+---------------------------------------------------------------+
| ASSO            | LSP                                         |
+-----------------+---------------------------------------------+
| ASSO_PARAM=A    | PLSP-ID=100, LSP-ID=1                       |
|                 | PLSP-ID=200, LSP-ID=1                       |
+---------------------------------------------------------------+

                Figure 9: Content of PCE-ASSO-DB
~~~

The content of the PCE-ASSO-DB is unchanged, as shown in Figure 9.

The PCC decides to delete the second LSP.  The PCC sends PCRpt(R-FLAG=1,
PLSP-ID=200, LSP-ID=1).

~~~
+---------------------------------------------------------------+
| ASSO            | LSP                                         |
+-----------------+---------------------------------------------+
| ASSO_PARAM=A    | PLSP-ID=100, LSP-ID=1                       |
+---------------------------------------------------------------+

                Figure 10: Content of PCE-ASSO-DB
~~~

Only the first LSP remains in the Association, as shown in Figure 10.

The PCC decides to remove the first LSP from the Association, but not
delete the LSP itself.  The PCC sends PCRpt(R-FLAG=0, PLSP-ID=100, LSP-
ID=1, ASSO_PARAM=A, ASSO_R_FLAG=1).  The PCE-ASSO-DB is now empty.

~~~
+---------------------------------------------------------------+
| ASSO            | LSP                                         |
+-----------------+---------------------------------------------+
| -               |                                             |
+---------------------------------------------------------------+

                Figure 11: Content of PCE-ASSO-DB
~~~

The Association is now empty, as shown in Figure 11.

## Switch Association during MBB

The following example illustrates how a Tunnel goes through MBB
and switches from Association A to Association B.

Under [RFC8231], Sections 6.2 and 7.3.1, each path signaled during MBB
is a distinct LSP instance identified by its LSP-IDENTIFIERS TLV and
reported in a separate PCRpt message. Under [RFC8697], Section 6.3.1,
when an LSP is first reported to the PCE, the PCRpt message includes all
association groups to which it belongs, while subsequent PCRpt messages
for that LSP include only modified or removed associations. Applying
that rule at the LSP-instance (LSP-ID) level means that each new LSP
does not inherit the Association membership of any previous LSPs within
the same Tunnel; its initial PCRpt explicitly reports its own
Association membership. This allows a Tunnel to have two concurrent LSPs
in different Associations while transitioning from one Association to
another.

The PCC creates the first LSP.  The PCC sends PCRpt(R-FLAG=0, PLSP-ID=100,
LSP-ID=1, ASSO_PARAM=A, ASSO_R_FLAG=0).

~~~
+---------------------------------------------------------------+
| ASSO            | LSP                                         |
+-----------------+---------------------------------------------+
| ASSO_PARAM=A    | PLSP-ID=100, LSP-ID=1                       |
+---------------------------------------------------------------+

                Figure 12: Content of PCE-ASSO-DB
~~~

The resulting content of the PCE-ASSO-DB is shown in Figure 12.

The PCC creates the MBB LSP in a different Association.  The PCC sends
PCRpt(R-FLAG=0, PLSP-ID=100, LSP-ID=2, ASSO_PARAM=B, ASSO_R_FLAG=0).

~~~
+---------------------------------------------------------------+
| ASSO            | LSP                                         |
+-----------------+---------------------------------------------+
| ASSO_PARAM=A    | PLSP-ID=100, LSP-ID=1                       |
+---------------------------------------------------------------+
| ASSO_PARAM=B    | PLSP-ID=100, LSP-ID=2                       |
+---------------------------------------------------------------+

                Figure 13: Content of PCE-ASSO-DB
~~~

The two LSPs of the Tunnel are now in different Associations, as shown
in Figure 13.

The PCC deletes the old LSP.  The PCC sends PCRpt(R-FLAG=1, PLSP-ID=100, LSP-
ID=1).

~~~
+---------------------------------------------------------------+
| ASSO            | LSP                                         |
+-----------------+---------------------------------------------+
| ASSO_PARAM=B    | PLSP-ID=100, LSP-ID=2                       |
+---------------------------------------------------------------+

                Figure 14: Content of PCE-ASSO-DB
~~~

Only the new LSP in Association B remains, as shown in Figure 14.

# Computation Constraints

As well as reporting any state change in the network on a PCRpt message
([RFC8231], Section 6.1), a PCC may also change the parameters of a
delegated LSP. For example, it may remove or modify the computation
constraints, such as those carried in the LSPA ([RFC5440], Section 7.11),
METRIC ([RFC5440], Section 7.8), and BANDWIDTH ([RFC5440], Section 7.7)
objects within the intended-attribute-list ([RFC8231], Section 6.1), that
it wishes the PCE to apply when computing updated paths in the future.

Unlike the ASSOCIATION object ([RFC8697], Section 6.3.1), constraint
objects such as LSPA, METRIC, and BANDWIDTH do not have an explicit
removal flag. Implementations therefore treat each PCRpt as carrying the
current constraint set: if a previously included constraint object is
absent on a subsequent PCRpt, that constraint no longer applies. For
example, if a first PCRpt includes an LSPA object with affinity
constraints and a subsequent PCRpt omits the LSPA object, those affinity
constraints are removed. The same applies to other constraint objects
without a removal flag (noting that, per [RFC8231], Section 6.1, if the
entire intended-attribute-list is omitted, a PCE may fall back to the
actual-attribute-list).


# Overload and Overwhelm Considerations

[RFC5440], Section 7.14 defines the concept of an Overloaded PCE using a
PCNtf message carrying a NOTIFICATION object with Notification-type=2
(Overloaded PCE). Notification-value=1 indicates that the PCE is
currently in an overloaded state and instructs that "no other requests
should be sent to that PCE until the overloaded state is cleared," while
Notification-value=2 clears the overloaded state. An optional
OVERLOADED-DURATION TLV may be included to convey an estimated duration
in seconds. [RFC5440], Section 7.14 also recommends dual-threshold
hysteresis and dampening on the PCE to avoid oscillation, and notes that
Notification-type=2 is unidirectional (PCE to PCC only): if a PCE
receives Notification-type=2 from a PCC, it silently ignores it.

[RFC8231] builds upon [RFC5440] by introducing the concept of a
Stateful PCE, which allows delegation of LSP control to a single PCE
([RFC8231], Section 5.7). However, [RFC8231] does not modify the
[RFC5440] Notification-type=2 overload mechanism. According to
[RFC8231], Section 5.7, a PCE maintains delegation until it is revoked
by the PCC ([RFC8231], Section 5.7.2) or returned back to the PCC by
the PCE ([RFC8231], Section 5.7.3). As a result, a PCE in an overload
state still retains LSP delegation. For PCC-initiated LSPs, the PCC may
revoke delegation from the overloaded PCE and maintain control locally
or redelegate it to another PCE. For PCE-initiated LSPs, since the PCC
cannot revoke delegation on an active session ([RFC8281], Section 6),
only the overloaded PCE may return the delegation to the PCC.

When reacting to any overload or overwhelm indication, implementations
should consider network-wide impact ([RFC5440], Section 7.14; [RFC8733],
Section 5.7). Because multiple PCCs typically receive the same
indication simultaneously, redirecting all requests or moving all LSP
delegations at once from an overloaded PCE to a backup PCE can cascade
overload across PCEs and cause thrashing.

## Path Computation Requests (PCReq)

Under [RFC5440], Section 7.14, when a PCE sends Notification-type=2 with
Notification-value=1 and includes no RP objects, already pending PCReq
messages remain queued to be served, while no new PCReq messages are
expected until overload clears or the OVERLOADED-DURATION timer expires.
If specific pending requests cannot be served, the PCE includes their RP
objects in the overload PCNtf to cancel them. A PCC implementation may
wait using backoff until the PCE clears overload, or send new PCReq
messages to a backup, non-overloaded PCE while pacing redirection to
avoid cascading overload onto the backup PCE.

## LSP State Reports (PCRpt) toward an Overloaded PCE

The guidance in this section clarifies behavior for reports and does not
modify [RFC5440] or [RFC8231]. Any change that would require a PCC to
stop sending reports toward an overloaded PCE would be an update to
[RFC5440] and is out of scope for this document.

There is a trade-off in how a PCC handles PCRpt messages while a PCE
signals that it is overloaded. Fully reprocessing a flood of PCRpt
messages consumes CPU and memory on the PCE, and so continuing to send
reports could prolong or worsen the overload condition. However, the
longer the PCE is without the latest reported state, the more likely it
is to compute paths using stale information.

What it means for a PCE to be overloaded is implementation specific. For
example, an implementation may use separate resources for ingesting
reports and for performing computation, in which case it may be
overloaded for computation while still able to process reports. A PCE
may also wish to remain synchronized with the network without yet
participating in active computation, for example while a new instance is
being bootstrapped.

Given these trade-offs, the following describes the behavior a PCC may
adopt toward an overloaded PCE. Sending reports as usual is the
baseline interoperable behavior and pacing reports is an optional local
behavior:

* Sending reports as usual: the PCC continues to send PCRpt messages so
  that the PCRPT-LSP-DB on the PCE remains synchronized. This is the
  baseline behavior and requires no change to existing implementations.

* Throttling (holding or pacing) reports: the PCC may make a local
  decision about whether to immediately send a PCRpt message to the PCE
  or to hold that message until the PCE indicates it is no longer
  overloaded. Note that [RFC8231], Section 6.1 disallows state
  compression or pruning of PCRpt messages from the PCC egress queue, so
  throttling refers to delaying or pacing transmission rather than
  dropping state reports. This decision may depend on how significant
  the change to the LSP is, how long the message has been held, and how
  many other messages are held for the same reason. In all cases the PCC
  should log the situation, applying thresholding to the rate of
  generation of log events, so that an operator can determine what is
  happening.

Stopping reports entirely while the PCE is overloaded is not
recommended, because it risks the PCRPT-LSP-DB on the PCE going out of
sync with the network for the full duration of the overload condition.

The decision to throttle cannot depend on local policy alone, because
some reports remain significant regardless of policy. At a minimum, the
following reports should not be throttled:

* A PCRpt sent in response to a PCUpd ([RFC8231], Section 6.2) or a
  PCInitiate ([RFC8281], Section 5.3), since a PCE may still take
  actions on delegated or PCE-initiated LSPs while marked overloaded.
* PCRpt messages sent as part of State Synchronization during session
  establishment ([RFC8231], Section 5.6).

A PCC may throttle other less significant reports such as frequent or
redundant updates, for example local protection availability flags.

As an alternative to per-report throttling, a PCE under overload
may selectively close one or more PCEP sessions, choosing which
sessions to prioritize. When the overload condition clears, the
sessions are re-established and standard State Synchronization
([RFC8231], Section 5.6) brings the PCE back in sync with the latest
state. This avoids the complexity of deciding, on a per-report basis,
which reports to hold or pace.

## LSP Updates and Instantiations (PCUpd and PCInitiate) under Load

While a PCE is signaling overload (Notification-type=2), it still
retains active delegations and may continue to send PCUpd messages (for
example, to return delegation per [RFC8231], Section 5.7.3 or to respond
to critical network events) or PCInitiate messages (for example, to
delete PCE-initiated LSPs per [RFC8281], Section 5.4). Per [RFC8231],
Section 6.2 and [RFC8281], Section 5.3, the PCC continues to process
received PCUpd and PCInitiate messages and responds with the
corresponding PCRpt or PCErr messages.

Conversely, a PCC itself can become loaded by frequent PCE-originated
updates, such as repeated PCUpd messages triggered by frequent metric
changes or rapid PCInitiate churn. Because [RFC5440] Notification-type=2
cannot be sent from a PCC to a PCE, existing PCEP specifications address
PCC-side load through the following mechanisms rather than a general
PCC-overload notification:

* PCE-side rate limiting and dampening: [RFC8231], Section 9.6 advises
  that implementations allow limits to be placed on the rate of PCUpd
  messages sent and processed, as well as on the rate of updates to the
  same LSP, to avoid signaling overload (for example, dampening rapid
  metric-driven recomputations on the PCE).
* PCC-side PCUpd ingress-queue state compression: [RFC8231], Section 6.2
  permits a PCC receiving PCUpd messages for the same LSP faster than it
  can signal them to prune intermediate queued PCUpd messages and
  process only the latest update (while signaling for that LSP is not
  already underway), sending no PCRpt or PCErr for the pruned requests.
  This contrasts with PCRpt handling, where [RFC8231], Section 6.1
  prohibits state compression.
* PCC-side PCInitiate limits: [RFC8281], Section 9.1 allows a PCC to
  limit the number or resource share of PCE-initiated LSPs and the
  frequency of instantiation flaps, responding with PCErr
  (Error-type=19, Error-value=6 for LSP limit reached or Error-value=10
  for operation-frequency limit reached) and dropping excess initiation
  requests.
* Transport flow control: [RFC8231], Section 6.2 notes that PCEP relies
  on TCP for message-level flow control between PCEP speakers.

## Session-Control Messages

During overload or overwhelm conditions, session liveness and control
messages, specifically Keepalive ([RFC5440], Section 6.3), PCErr
([RFC5440], Section 6.7), Close ([RFC5440], Section 6.8), and
overload-clearing PCNtf ([RFC5440], Section 6.6), continue to be
exchanged normally. Delaying or starving Keepalive processing can cause
DeadTimer expiration and unintended session teardown, which in turn
triggers LSP state cleanup and full State Synchronization ([RFC8231],
Section 5.6) upon reconnect, compounding the overload condition.

# Security Considerations

This document does not define any new protocol mechanisms and does not
change the PCEP messages or objects defined in [RFC5440], [RFC8231],
[RFC8281], [RFC8697], or [RFC8733]. The security considerations of those
documents therefore continue to apply.

The clarifications in this document aim to reduce the risk of
operational and interoperability issues that arise when implementations
interpret PCEP behavior differently. Such divergence can have
security-relevant consequences: inconsistent handling of reported state
can cause a PCE to compute or install paths based on an inaccurate view
of the network, and uncoordinated reactions to an overloaded PCE (such
as sustaining a flood of reports or simultaneously shifting requests and
delegations onto backup PCEs) can amplify a denial-of-service condition
across PCEs. Conversely, holding or pacing PCRpt messages toward an
overloaded PCE, as described in the Overload and Overwhelm
Considerations section, can delay the visibility of state changes,
including those resulting from misconfiguration or compromise. The
logging described in that section helps an operator detect such
situations. Selective closing of PCEP sessions during overload, as well
as PCUpd and PCInitiate rate limiting ([RFC8231], Section 10.3;
[RFC8281], Section 9.1), are operational controls that should be
governed by local policy.

# Manageability Considerations

The logical datastores described in this document (the PCRPT-LSP-DB,
the optional EXTENDED-LSP-DB, and the PCE-ASSO-DB) are useful points of
operational visibility. Where an implementation exposes them, they map
naturally onto state data models, for example YANG. An operator
benefits from being able to read these datastores in order to
understand the state held by a PCEP speaker.

Because the PCRPT-LSP-DB on a PCC and on a PCE can lag one another
during the convergence windows described in the Synchronization
section, an operator may need to verify that the two are aligned. This
can be done, for example, by comparing the set of reported LSPs and
their last-reported state, or by observing the state synchronization
procedures of [RFC8231], Section 5.6.

As described in the Overload and Overwhelm Considerations section, a PCC
that throttles or holds PCRpt messages toward an overloaded PCE should
log that it is doing so, applying thresholding to the rate of log
generation, so that an operator can determine what is happening.
Operators also benefit from configurable controls for message rate
limits ([RFC8231], Section 9.6) and feature-specific reporting intervals
and thresholds ([RFC8733], Section 6.1) to prevent control-plane and
signaling overload at scale.

# IANA Considerations

This document has no IANA actions.

--- back

# Acknowledgments
{:numbered="false"}

The authors would like to thank Adrian Farrel for a thorough review on this document
and Tom Petch, Boris Hassanov, Ketan Talaulikar, and Julien Meuric for useful review
and feedback.

# Contributors
{:numbered="false"}

~~~
Dhruv Dhody
Huawei Technologies
Email: dhruv.ietf@gmail.com

Samuel Sidor
Cisco Systems
Email: ssidor@cisco.com

Mahendra Singh Negi
RtBrick Inc
Email: mahend.ietf@gmail.com
~~~
