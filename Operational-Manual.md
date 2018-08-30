---
title: Agilio SmartNIC vRouter Operational Manual
author: Proprietary and Confidential
date: 2017-02-28
toc: yes
toc-depth: 2
header-includes:
    - \usepackage{fancyhdr}
    - \pagestyle{fancy}
    - \fancyhead[C]{DRAFT}
    - \fancyfoot[L]{Â© 2016-2017 Netronome Systems, Inc.}
    - \fancyfoot[R]{Proprietary and Confidential}
---
******
**COPYRIGHT**

No part of this publication or documentation accompanying this Product
may be reproduced in any form or by any means or used to make any derivative
work by any means including but not limited to by translation,
transformation or adaptation without permission from Netronome Systems,
Inc., as stipulated by the United States Copyright Act of 1976. Contents are
subject to change without prior notice.

**WARRANTY**

Netronome warrants that any media on which this documentation is
provided will be free from defects in materials and workmanship under normal
use for a period of ninety (90) days from the date of shipment. If
any defect in any such media should occur during this 90-day period, the
media may be returned to Netronome for a replacement.

NETRONOME DOES NOT WARRANT THAT THE DOCUMENTATION SHALL BE ERROR-FREE.
THIS LIMITED WARRANTY SHALL NOT APPLY IF THE DOCUMENTATION OR MEDIA HAS BEEN
(I) ALTERED OR MODIFIED; (II) SUBJECTED TO NEGLIGENCE, COMPUTER OR
ELECTRICAL MALFUNCTION; OR (III) USED, ADJUSTED, OR INSTALLED OTHER THAN IN
ACCORDANCE WITH INSTRUCTIONS FURNISHED BY NETRONOME OR IN AN ENVIRONMENT
OTHER THAN THAT INTENDED OR RECOMMENDED BY NETRONOME.

EXCEPT FOR WARRANTIES SPECIFICALLY STATED IN THIS SECTION, NETRONOME
HEREBY DISCLAIMS ALL EXPRESS OR IMPLIED WARRANTIES OF ANY KIND, INCLUDING,
WITHOUT LIMITATION, ANY IMPLIED WARRANTIES OF MERCHANTABILITY,
NON-INFRINGEMENT AND FITNESS FOR A PARTICULAR PURPOSE.

Some jurisdictions do not allow the exclusion of implied warranties,
so the above exclusion may not apply to some users of this documentation.
This limited warranty gives users of this documentation specific legal
rights, and users of this documentation may also have other rights which
vary from jurisdiction to jurisdiction.

**LIABILITY**

Regardless of the form of any claim or action, Netronome's total
liability to any user of this documentation for all occurrences combined,
for claims, costs, damages or liability based on any cause whatsoever and
arising from or in connection with this documentation shall not exceed the
purchase price (without interest) paid by such user.

IN NO EVENT SHALL NETRONOME OR ANYONE ELSE WHO HAS BEEN INVOLVED IN
THE CREATION, PRODUCTION, OR DELIVERY OF THE DOCUMENTATION BE LIABLE FOR ANY
LOSS OF DATA, LOSS OF PROFITS OR LOSS OF USE OF THE DOCUMENTATION OR FOR ANY
SPECIAL, INCIDENTAL, CONSEQUENTIAL, EXEMPLARY, PUNITIVE, MULTIPLE OR OTHER
DAMAGES, ARISING FROM OR IN CONNECTION WITH THE DOCUMENTATION EVEN IF
NETRONOME HAS BEEN MADE AWARE OF THE POSSIBILITY OF SUCH DAMAGES. IN NO
EVENT SHALL NETRONOME OR ANYONE ELSE WHO HAS BEEN INVOLVED IN THE CREATION,
PRODUCTION, OR DELIVERY OF THE DOCUMENTATION BE LIABLE TO ANYONE FOR ANY
CLAIMS, COSTS, DAMAGES OR LIABILITIES CAUSED BY IMPROPER USE OF THE
DOCUMENTATION OR USE WHERE ANY PARTY HAS SUBSTITUTED PROCEDURES NOT
SPECIFIED BY NETRONOME.

******

# Revision History

|Date        |Revision |Author    |Description                           |
|------------|:-------:|----------|--------------------------------------|
| 2016-12-13 |   0.1   |C.Telfer  |Initial commit of the document        |
| 2016-12-21 |   1.0   |T.Gol     |More details added to various sections|
| 2017-02-07 |   1.1   |J.Hickman |Updated troubleshoot section          |
| 2017-03-10 |   1.2   |J.Hickman |Updated nfp counters section          |

# Introduction

The Netronome Agilio Accelerated vRouter (AVR) implementation
transparently accelerates the OpenContrail vRouter dataplane by
partially offloading forwarding and encapsulation functions to the
Netronome Agilio SmartNIC.  The AVR system itself consists of user-space,
kernel-space and firmware components.  These components "hook" into the
vRouter datapath at five key places:

  * in the vRouter kernel module during configuration operations
  * in the kernel at the 'netdev-layer' by defining representative
      network interfaces
  * in the vRouter port control script when adding and deleting
      virtual interfaces
  * in the OpenStack Nova framework when managing how virtual interfaces
      get represented to the OpenStack network database
  * in the Fab scripts used to provision OpenContrail compute nodes
With the exception of the Nova changes, these hooks all occur through
well-defined APIs.  The net effect of this approach is that an
OpenContrail user should be all but unaware that the acceleration is
occurring except for the improvement in performance.

![Accelerated vRouter Architecture](./images/vr-arch-combined.png)

Nevertheless, prudent design demands sufficient infrastructure to
determine the root cause of any issue that occurs in an actual
deployment.  The purpose of this manual is to describe the tools and
techniques that an operator or troubleshooter has at their disposal to
analyze an AVR-enabled system.  This document contains the following
sections:

  * Debugging tools
    * nfp-vrouter-status utility
    * Juniper CLI utilities
    * Kernel module sysfs and debugfs interfaces
    * Pure Fallback (Promiscuous) mode
    * AVR Internal Counters
  * Other system components
    * Representative (fallback) interfaces
    * `vrouter-port-control`
    * `virtiorelayd`
  * AVR troubleshoot generation

This guide assumes that the user has read and comprehended the overall
offloading architecture as described in
[https://github.com/Netronome/opencontrail-blueprints/blob/master/Hardware-Acceleration-Blueprint.md](https://github.com/Netronome/opencontrail-blueprints/blob/master/Hardware-Acceleration-Blueprint.md).
Netronome's hardware acceleration also includes one further key
component not described in that document:  the Virtio relay daemon
(virtiorelayd).  This component proxies SR-IOV traffic into Virtio
interfaces in the VM.  While it is not absolutely required,
all current Netronome vRouter deployments enable it.

# Debugging tools
There is a set of CLI based tools that are available to the user to debug the
operational state of the AVR system. In addition to all the existing Juniper CLI
debugging utilities that can be used to gather detailed information about
vRouter's state of the dataplane in the kernel as well as modify that state,
the user also has the ability to gather detailed information about the operational state
of the dataplane in the firmware using similar AVR debugging tools provided.

The following sections provide details on these debugging tools available on the
AVR system including the existing Juniper CLI utilities.

## nfp-vrouter-status utility

Similar to contrail-status or openstack-status commands that are used to display
summary information on the health of the contrail (or openstack) components
running in the system, /opt/netronome/libexec/nfp-vrouter-status can be used to
display high level status about the health of nfp_vrouter components.

It can be run as follows:

    # /opt/netronome/libexec/nfp-vrouter-status 
    Overall System State ... [PASS]

It can also generate a more detailed report on the status as below:

    # /opt/netronome/libexec/nfp-vrouter-status  -r
    Version info:
    ------------------
    nfp_vrouter module rev:                      ... d2b9c67f1c79739bcb9d6656b5ad8510c236b0ed 
    Firmware rev:                                ... 9d48c6150a4604657ffd94697723c182965518d8
    Firmware flowenv rev:                        ... f60e4e18c4c7
    Firmware global reorder rev:                 ... 25c868a8c724
    Firmware NFD rev:                            ... a1c02ff5aaff
    
    Agilio vRouter Health Report:
    ------------------
    NFP: Card Detected                           ... [PASS]
    NFP: Firmware Loaded                         ... [PASS]
    NFP: Control Message Channel Responsive      ... [PASS]
    NFP: Ingress NBI Backed Up                   ... [PASS]
    NFP: Parity Errors                           ... [PASS]
    Kernel Module: nfp                           ... [PASS]
    Kernel Module: nfp_vrouter                   ... [PASS]
    Kernel Module: vrouter                       ... [PASS]
    Userspace Process: virtiorelayd              ... [PASS]
    
    Overall System State	 [PASS]

If a component shows a falure, running the utility with the "-v" option
will suggest an action to resolve problem, such as:

    # /opt/netronome/libexec/nfp-vrouter-status -v
    [0] Userspace Process Not Running: virtiorelayd
    Affected Component = sw.host
    Recommended Action = restart.software


## Juniper CLI utilities

Juniper vRouter implementation already provides a set of shell prompt utilities 
that display detailed information on the state of the vRouter kernel module,
allowing the user to dump various tables maintained by the vRouter kernel module,
as well as detailed statistics related to packet processing and traffic stats.
Some of these utilities also allows the user to modify the content of the
dataplane tables.

More detail on these Juniper vRouter utilities can be found at the Juniper
Contrail wiki website.

**Note:** These Juniper CLI utilities have been improved where appropriate to
also query (or modify) the contents of the corresponding table on the NFP,
allowing the user to continue to use these utilities exactly as before while
also having the ability to seamlessly verify the consistency between the
operational states on the vRouter kernel and the NFP. More details on this
ability can be found in the next section.

### Juniper CLI utilities to display / modify vRouter dataplane tables

The following utilities can be used to display the contents of the
dataplane tables as well as modify them:

  * **vif:** Inspect vrouter interfaces associated with the vrouter module.
  * **flow:** Display active flows in a system.
  * **rt:** Display routes in a VRF.
  * **mpls:** Display the input label map (ILM) programmed into the vrouter.
  * **mirror:** Display the mirror table entries.
  * **vxlan:** Display the vxlan table entries.
  * **nh:** Display the next hops programmed on the vRouter.

For traffic that is offloaded on the NFP, AVR maintains a similar set of dataplane
tables located in NFP memory, matching in content those in host memory used by
the kernel vRouter module. The entries in the NFP tables are programmed along
with the entries in the kernel vRouter tables.

Normally the vRouter tables are populated by the agent, but the utilities listed
above can also be used to modify these tables. Whether it is the agent or these
utilities that end up modifying the tables in the vRouter kernel module, the
corresponding NFP tables are appropriately modified to reflect the change on the
NFP.

When displaying the contents of the kernel dataplane tables via the Juniper CLI
utilities listed above, the corresponding entry will also be read from the NFP
table, and a warning will be logged to syslog (or dmesg) if entry does not match,
alerting the user to a discrepancy between the dataplane state on the kernel and
the NFP.

The warnings issued contain the following formatting:

    Inconsistency in TABLE offload table field=FIELD... idx=INDEX offload=VALUE kernel=VALUE

where the differing values on the kernel versus the NFP for the table field in
question are displayed.

### Statistics

The following Juniper CLI utilites can be used to display statistics information
related to the vRouter dataplane:

  * **vrfstats:** Display next hop statistics for a particular VRF.
  * **dropstats:** Inspect packet drop counters in the vRouter.
  * **vif:** Display interface statistics.

Statistics from offloaded traffic on the NFP are also included in these statistics.

#### dropstats:

By default, output of dropstats includes total drop counts originating both
in the kernel and on the NFP. Specifying the "-o" flag will return only the NFP
dropstats.

The table below specifies the NFP drop counters that get added into the
corresponding host-reported dropstats.

Several of these counters are generated by the addition of two NFP counters,
as indicated in the table.

|Counter              |Description                                            |
|---------------------|-------------------------------------------------------|
|Invalid IF           |INVALID_VIF (From-host + From-wire)                    |
|IF Drop              |SVC_IF_RX_BMCAST (From-host)                           |
|Flow NAT no rflow    |FLOW_ACT_NAT_RFLOW_INVALID (From-host + From-wire)     |
|Flow Action Drop     |FLOW_DROP (From-host + From-wire)                      |
|Flow Action Invalid  |FLOW_ACT_INVALID (From-host + From-wire)               |
|Discards             |NH_DISCARD (From-host)                                 |
|TTL Exceeded         |INVALID_MPLS_TTL (From-wire)                           |
|Invalid Label        |INVALID_MPLS_LABEL (From-wire)                         |
|Checksum errors      |CSUM_ERR (From-wire) + INNER_CSUM_ERR (From-wire)      |
|Invalid VNID         |INVALID_VNID (From-wire) + UNKNOWN_VNID (From-wire)    |
|Invalid Source       |RPF_FAIL (From-host + From-wire)                       |
|No L2 Route          |L2_LKP_MISS (From-host) + VXLAN_L2_MISS (From-wire)    |

#### vrfstats:

NHOP statistics for offloaded traffic are included in the total viewed by
vrfstats on the host.

Below is a table that maps each vrfstats counters to the condition that
increments them on the NFP offload processing.

|Counter              |Description                                             |
|---------------------|--------------------------------------------------------|
|Discard              |Packet hit a discard nhop.                              |
|Receives             |Packet hit a receive nhop.                              |
|L2 Receives          |Packet hit an L2 receive nhop.                          |
|Encaps               |Packet hit an L3 encap nhop.                            |
|L2 Encaps            |Packet hit an L2 encap nhop.                            |
|Udp Tunnels          |Packet hit a UDP Tunnel nhop (to a mirror destination)  |
|Udp Mpls Tunnels     |Packet hit an MPLS UDP Tunnel nhop.                     |
|Gre Mpls Tunnels     |Packet hit a GRE Tunnel nhop.                           |
|Vxlan Tunnels        |Packet hit a Vxlan Tunnel nhop.                         |
|ECMP Composites      |Packet hit an ECMP composite nhop.                      |

#### vif:

Offloaded traffic statistics for an interface are included in the total
statistics displayed by the *vif* command on the host.

To view only the offloaded portion of the vif statistics, use vr_vif_cntrs:

/opt/netronome/libexec/vr_vif_cntrs

vif_cntrs [options]

options:

-v, --vif <vif index> Select a specific VIF index 0 - 63 (default all)

-e, --vif_end <vif end index> Select a ending VIF index

-n, --nfp <nfp num>  Select which NFP to access (default 0)

-c, --clear   Clear counters after reading NOT IMPLEMENTED

-z, --zero    Print only non zero counters

-a, --align   Align counter values

|Counter              |Description                                            |
|---------------------|-------------------------------------------------------|
|VIF Input bytes      |Offloaded RX bytes for specific vif                    |
|VIF Input packets    |Offloaded RX packets for specific vif                  |
|VIF Input errors     |Offloaded RX errors for specific vif                   |
|VIF Output bytes     |Offloaded TX bytes for specific vif                    |
|VIF Output packets   |Offloaded TX packets for specific vif                  |
|VIF Output errors    |Offloaded TX errors for specific vi                    |

## Kernel Module Sysfs and Debugfs Interfaces

In addition to the debug consistency checking mentioned in the sections above
in 'Juniper CLI Utilities', the contents of the NFP tables can be read directly
using debugfs interface on the host. The following table specifies the list of
files that contain a formatted dump of tables read directly from NFP as well as
the method to display the corresponding vRouter kernel table.

|NFP table via debugfs                            |Corresponding kernel vRouter table   |
|-------------------------------------------------|-------------------------------------|
|/sys/kernel/debug/nfp_vrouter/bond               |cat /proc/net/bonding/bond0          |
|/sys/kernel/debug/nfp_vrouter/flowtable          |flow -l                              |
|/sys/kernel/debug/nfp_vrouter/l2                 |rt --family bridge --dump [vrf]      |
|/sys/kernel/debug/nfp_vrouter/mirror             |mirror --dump                        |
|/sys/kernel/debug/nfp_vrouter/mpls               |mpls --dump                          |
|/sys/kernel/debug/nfp_vrouter/nexthop            |nh --list                            |
|/sys/kernel/debug/nfp_vrouter/vif                |vif --list                           |
|/sys/kernel/debug/nfp_vrouter/vxlan              |vxlan --dump                         |
|/sys/kernel/debug/nfp_vrouter/routes/nfplpm_state|rt --dump [vrf]                      |

## Pure Fallback (Promiscuous) Mode

Agilio vRouter has a "promiscuous mode" for debugging which, when enabled, will
instruct the SmartNIC to unconditionally send all traffic via the host fallback
path for the vRouter kernel module to process rather than doing the processing
on the SmartNIC itself.  This mode effectively disables hardware offload
processing.  Note that the vRouter configuration on the SmartNIC will continue
to be synchronized with the host while in promiscuous mode.

This debugging feature is useful for comparing the dataplane logic of SmartNIC
offload processing to the vRouter kernel module on the host when the user wants
to verify that the forwarding decisions made by SmartNIC exactly follow ones
that would have been made by the vRouter kernel module on the host.  This mode
also allows for running packet capture, such as tcpdump, on the representative
fallback interfaces which normally would not see traffic that is fully
offloaded by the SmartNIC.

To enable promiscuous mode, issue the command:

    # echo 1 > /sys/module/nfp_vrouter/control/promiscuous

To disable promiscuous mode, issue the command:

    # echo 0 > /sys/module/nfp_vrouter/control/promiscuous

To verify you are in fact set in promiscous mode the nfp-vr-sysctrs should be
incrementing VRCNTR_WIRE_FBCK_PROMISC and VRCNTR_HOST_FBCK_PROMISC for all
packets until disabled.

**Note:** Once turned on, all data traffic is pushed onto the control channel
which has limited BW capacity and user traffic may suffer in terms of
performance in case of high volume data. This mode should be turned on only for
a limited time, enough to observe vRouter forwarding behavior in question for
comparison with the corresponding SmartNIC behavior.

## AVR Internal Counters

The SmartNIC keeps local counters to track how it dispositions packets
that it processes.  The SmartNIC receives packets from two sources:
from the underlay network (i.e. from "the wire") and from the host via
PCIe.  Packets undergo different processing depending on whether they
arrive from the wire or from the host.  For example, there is no attempt
to decapsulate packets arriving from the host from an underlay tunnel.

A user can display the current set of AVR internal system counters by
running the following script which comes as part of an AVR installation:

    # /opt/netronome/libexec/nfp-vr-syscntrs.sh

When run without arguments, it displays every disposition counter in the
system.  If run with the '-z' option it prints only non-zero disposition
counters.  One can clear the counters by running the script with the
'-c' option.  (Note that this will not also print out the stats before
clearing.)  Finally, running the script with '-d' will show only those
counters that correspond to traditional vRouter dropstats counters.

The nfp-vr-syscntrs.sh script dumps several types of system counters.
It dumps receive counters that indicate the number of packets that
arrive at each type of source.  It also displays control message
counters that show how many control messages the SmartNIC has processed
from the host or sent to the host.  The 'nfp-vr-syscntrs.sh' script
prints transmit counters that track how many packets the SmartNIC tried
to handle completely from start to finish as well as how many it dropped
due to backpressure from the packet's ultimate destination.  Finally,
the script prints disposition counters that track how many packets the
SmartNIC either dropped or let fall back to the host vRouter for
processing for specific reasons.

### Receive Counters

The counters in this section track packet reception in the NFP.  All the
counters in this section begin with the prefix VRCNTR_RX\_.

| Prefix                 | Description                                         |
|------------------------|-----------------------------------------------------|
| WIRE                   | Counts the packets received from the underlay       |
| WIRE_ERR               | Counts errored frames received from the underlay    |
| HOST                   | Counts the packets received from the host           |
| HOST_ERR               | Counts errored frames received from the host        |

An errored frame from the wire indicates a frame like a runt packet or
one corrupted on ingress to the chip.  An errored frame from the host
indicates a misbehaving or malicious SR-IOV VFs.  Errored host frames
occasionally occur during creation/assignment/removal of VF due to PCIe
read errors of host memory.  Note that "packets received from the host"
include both packets from virtual interfaces and from the control
channel.

### Transmit Counters

The counters in this section track packets that the NFP could forward
completely from start to finish.  Each counter in this section starts
with either the prefix VRCNTR_FROM\_.

| Prefix                 | Description                                         |
|------------------------|-----------------------------------------------------|
| WIRE_EXPRESS_FWD_TO_VF | Packets from underlay forwarded to a VF             |
| WIRE_TX_HOST_ERR       |Packets from underlay to VF dropped due to congestion|
| HOST_EXPRESS_FWD_TO_WIRE|Packets from VF forwarded to the underlay network   |
| HOST_EXPRESS_FWD_TO_VF | Packets from VF forwarded to a VF                   |
| HOST_TX_HOST_ERR       | Packets from VF to VF dropped due to congestion     |

It is important to note that the FWD and ERR counters here are not
mutually exclusive.  The vRouter will increment a FWD counter if it
attempted to send a packet to the underlay or VF.  However, it will
*also* increment an ERR counter if that transmission was unsuccessful
due to congestion.  Also note that the VRCNTR_HOST_TX_HOST_ERR counter
can also increment when a packet is sent immediately to a host VF but
the system must drop it due to congestion.

### Disposition Counters

Disposition counters track different reasons for disposing a packet on the NFP,
whether it is *dropped* or sent to host vRouter via the *fallback* channel. They
are also further grouped based on whether the disposed packet was received from
the *underlay network* or the *host*.

Each disposition counter starts with one of four prefixes:

| Prefix                  | Description                                        |
|-------------------------|----------------------------------------------------|
| VRCNTR_FROM_WIRE_DROP\_ | dropped packet from wire                           |
| VRCNTR_FROM_WIRE_FBCK\_ | packet from wire falls back to host vRouter        |
| VRCNTR_FROM_HOST_DROP\_ | dropped packet from host                           |
| VRCNTR_FROM_HOST_FBCK\_ | packet from host falls back to host vRouter        |

The rest of the counter name after the prefix describes the reason that
the SmartNIC took the action that the counter counts.  The following
sections describe the individual counters in detail.

#### From-wire Drop Counters:

The counters in this section track the reasons for which packets received from
the underlay network are dropped.

The full name for each of these counters starts with
VRCNTR_FROM_WIRE_DROP\_.

| Counter              | Description                                           |
|----------------------|-------------------------------------------------------|
| INVALID_VIF          | No physical IF on the port that received the packet   |
| WRONG_MAC            | Received packet's destination MAC is not 'my mac'     |
| CSUM_ERR             | Underlay IP packet checksum failed                    |
| INNER_CSUM_ERR       | Overlay IP packet checksum failed                     |
| MTU_EXCEEDED         | Received packet length is bigger than IF mtu          |
| INVALID_MPLS_TTL     | MPLS TTL of the packet received on MPLS tunnel is 0   |
| INVALID_MPLS_LABEL   | NHOP lookup based on received label failed            |
| INVALID_VNID         | VNID in the VXLAN header of the received packet is 0  |
| UNKNOWN_VNID         | NHOP lookup based on received VXLAN VNID failed       |
| VXLAN_L2_MISS        | L2 lookup for dest mac. addr failed                   |
| RPF_FAIL             | Reverse Path Forwarding back to tunnel source failed  |
| FLOW_DROP            | Packet matched a flow with DROP action                |
| FLOW_ACT_INVALID     | Non-IPV4 overlay packet matched a flow with NAT action|
| FLOW_ACT_NAT_RFLOW_INVALID | NAT flow matched but no reverse flow exists     |

#### From-wire Fallback Counters:

The counters in this section track the reasons for which packets received from
the underlay network are sent to the vRouter kernel module via fallback channel.

The full name for each of these counters starts with
VRCNTR_FROM_WIRE_FBCK\_.

| Counter              | Description                                           |
|----------------------|-------------------------------------------------------|
| PROMISC              | System is in 'promiscuous' mode (full fallback)       |
| ETH_BMCAST           | Ethernet destination address is broadcast or multicast|
| VLAN_MISMATCH        | VLAN-tagged packet is not on underlay VLAN            |
| NON_ACCEL            | Packet is a SYN or has protos that NIC doesn't offload|
| NON_TUNNEL           | Packet from the underlay destined to the host         |
| IPV4_FRAG            | Packet is an IPv4 fragment                            |
| IPV4_LOW_TTL         | Packet is an IPv4 packet with a TTL of 1 or 0         |
| LPM_OVERFLOW         | Packet to non-underlay IP and route table overfull    |
| L3_LKP_MISS          | No route to packet's IP destination address           |
| VXLAN_L2_MISS        | No forward entry for VXLAN inner Ethernet dest addr   |
| NONLOCAL_VIF         | Next hop points to a VIF to present on the NIC        |
| FLOW_MISS            | No flow entry for the packet                          |
| RPF_TO_HOST          | RPF failed on ECMP NHOP or NHOP is to a VLAN/namespace|
| MIRROR               | Mirror packet on the host (deprecated)                |
| FLOW_DISABLED        | Flow entry being evicted soon due to TCP SYN or RST   |
| FLOW_NAT_TO_AGENT    | Flow entry with NAT action is marked as LINK_LOCAL    |
| FLOW_HOLD            | Flow is in a HOLD state                               |
| FLOW_ACT_UNKNOWN     | Flow entry has an unknown flow action                 |
| L3_NH_TYPE_UNKNOWN   | Forwarding next-hop is not supported by the NIC       |

#### From-host Drop Counters:

The counters in this section track the reasons for which packets received from
the host on a VF are dropped.

The full name for each of these counters starts with
VRCNTR_FROM_HOST_DROP\_.

| Counter              | Description                                           |
|----------------------|-------------------------------------------------------|
| INVALID_VIF          | No VIF found for the VF the packet was received on    |
| SVC_IF_RX_BMCAST     | Broadcast or mcast packet received on a service IF    |
| RPF_FAIL             | Source NHOP for received packet is invalid.           |
| FLOW_DROP            | Packet matched a flow with DROP action                |
| FLOW_ACT_INVALID     | Non-IPV4 overlay packet matched a flow with NAT action|
| FLOW_ACT_NAT_RFLOW_INVALID| NAT flow matched but no reverse flow exists      |
| NH_DISCARD           | L2 lookup on packet's dest MAC returned a discard NHOP|
| L2_LKP_MISS          | L2 lookup on packet's dest MAC failed                 |

#### From-host Fallback Counters:

The counters in this section track the reasons for which packets received from
the host on a VF are sent to the vRouter kernel module via fallback channel.

The full name for each of these counters starts with
VRCNTR_FROM_HOST_FBCK\_.

| Counter              | Description                                           |
|----------------------|-------------------------------------------------------|
| NON_ACCEL            | Packet is a SYN or has protos that NIC doesn't offload|
| PROMISC              | System is in 'promiscuous' mode (full fallback)       |
| SVC_IF_VLAN_MISMATCH | VLAN Lookup in the vrf assignment table failed        |
| VLAN_PRESENT         | VLAN tagged traffic from host on a non-service IF     |
| MIRROR               | Mirror packet on the host (deprecated)                |
| IPV4_LOW_TTL         | Packet is an IPv4 packet with a TTL of 1 or 0         |
| IPV6_LOW_HOPLIM      | Packet is an IPv6 packet with a hop limit of 1 or 0   |
| NON_IP               | NON-IP/IPv6 packet (deprecated: now NON_ACCEL)        |
| FLOW_MISS            | No flow entry for the packet                          |
| RPF_TO_HOST          | RPF failed on ECMP NHOP or NHOP to a VLAN/namespace IF|
| FLOW_DISABLED        | Flow entry being evicted soon due to TCP SYN or RST   |
| FLOW_NAT_TO_AGENT    | Flow entry with NAT action is marked as LINK_LOCAL    |
| FLOW_HOLD            | Flow is in a HOLD state                               |
| FLOW_ACT_UNKNOWN     | Flow entry has an unknown flow action                 |
| ETH_BMCAST           | Ethernet destination address is broadcast or multicast|
| LPM_OVERFLOW         | Routing table is overfull                             |
| ECMP_IDX_UNKNOWN     | Hit ECMP nexthop, but invalid ECMP index in flow entry|
| L3_ECMP_NH_TYPE_UNKNOWN |Nexthop pointed to by ECMP is unsupported in the NIC|
| L2_NH_TYPE_UNKNOWN   | Nexthop of L2 forwarding entry unsupported in the NIC |
| L3_MISS              | No route for the destination IP address               |
| NH_DISCARD           | Nexthop type is 'DISCARD'                             |
| L3_NH_TYPE_UNKNOWN   | Nexthop of L3 forwarding entry unsupported in the NIC |
| L2_LKP_MISS          | No L2 forwarding entry for destination MAC address    |
| NONLOCAL_VIF         | Traffic destined to a VLAN or a namespace interface   |
| TO_AGENT             | Dest VIF is neither a physical or virtual interface   |
| MTU_EXCEEDED         | Packet will exceed destination VIF's MTU              |

### Control Message Counters

The counters in this section track control messages sent from the host
to configure the NFP or transmit packets destined for representative
interfaces.  All the counters in this section begin with the prefix
VRCNTR_CMSG\_.

| Prefix                 | Description                                         |
|------------------------|-----------------------------------------------------|
| CONFIG                 | Counts config all messages from the host            |
| FLOW_ADDMOD            | Counts config flow add or modify messages           |
| FLOW_DEL               | Counts config flow delete messages                  |
| FLOW_TABLE_RESET       | Counts config flow table reset messages             |
| FLOW_MD_SET            | Counts config flow metadata set messages            |
| HEARTBEAT              | Counts config internal cmsg heartbeat messages      |
| ADMIN_UP               | Counts config messages to up a NFP interface        |
| ADMIN_DOWN             | Counts config messages to down a NFP interface      |
| PORT_MOD               | Counts config messages to modify a NFP interface    |
| UNKNOWN_DISCARD        | Counts config messages of an unknown type           |

Please see the section **A day in the life of a packet and AVR counters** at
the end of this document for a detailed example of which counters get incremented
as part of packet processing on the SmartNIC.

# Other System Components

## Representative (fallback) interfaces
Representative interfaces (also referred to as fallback interfaces) are Linux
netdevs which are named nfp_pX (for physical interface, X being physical port)
or nfp_v0.X (for virtual interfaces, X being virtual function).  These
interfaces are used by kernel vRouter to handle fallback traffic, i.e. traffic
which SmartNIC does not offload.  These interfaces can be listed using standard
Linux utils such as ifconfig, and the Contrail util `vif --list` will map these
interfaces to physical and virtual vifs.  Note that since most traffic gets
offloaded on the SmartNIC, packet captures such as tcpdump will not show the
bulk of traffic unless the debug `Pure Fallback (Promiscuous) Mode` is used.


## `vrouter-port-control`
The `vrouter-port-control` script is a tool for communicating port adds and
deletes to the Contrail vRouter Agent.

This program has three main subcommands: `add`, `delete`, and `config`. There
are also ancillary commands such as `iommu_check`. Run
`vrouter-port-control -h` for a complete list.

Help for individual subcommands is available using the
`vrouter-port-control -- COMMAND -h` syntax. For example, to get help on the
`add` subcommand, run `vrouter-port-control -- add -h`.

This program is configured using the file
`/etc/contrail/vrouter-port-control.conf`. Most command-line options can be
specified in the configuration file, although this will produce undesirable
results for certain options (e.g., `--neutron-port`). Note that by default this
file is only readable by root.

Log messages are written to `/var/log/contrail/vrouter-port-control.log` by
default. When running the program from the command line, it is convenient to
send log messages to `stderr` by adding `--log-file=/dev/stderr` to the command
line.

`vrouter-port-control` stores information about vRouter network ports in an
SQLite database (by default, `/var/lib/netronome/vrouter/vrouter.sqlite3`). For
each port, the database stores:

* The port's hardware acceleration mode (SR-IOV, VirtIO, unaccelerated).
* The virtual function mapping for hardware-accelerated ports.

### config

The `config` subcommand selects the hardware acceleration mode for a port
(based on flavor, image metadata, and compute node configuration in
`/etc/contrail/vrouter-port-control.conf`). The normal selection mechanism can
be overridden with the `--hw-acceleration-mode` command line option.

`config` allocates SR-IOV virtual functions for accelerated ports. These
allocations are temporary: ports must be plugged within a configurable timeout
(typically 1h) to make them permanent.

`config` can optionally edit a Nova `LibvirtConfigGuestInterface` object to
allow Nova to generate the proper XML to plug the port.

### add

The `add` subcommand performs a "port plug" operation. It informs the AVR
firmware and `virtiorelayd` of accelerated ports as needed, then contacts the
Contrail vRouter Agent and informs the agent of the new port.

This subcommand can also handle unaccelerated ports (TAP interfaces) and DPDK
ports.

Ports must be configured with a hardware acceleration mode (via `config`)
before calling `add`. This is because the `add` subcommand does not accept the
`--flavor` and `--image-metadata` command-line options, and therefore it does
not have enough information to make a hardware acceleration mode policy
decision.

A port can be plugged without prior configuration by passing `add` the
`--hw-acceleration-mode` option.

### delete

The `delete` subcommand performs a "port unplug" operation. It informs the AVR
firmware, `virtiorelayd`, and the Contrail vRouter Agent of the unplug
operation, and releases any SR-IOV virtual function allocated by `config`.

### Controlling the hardware acceleration mode

`vrouter-port-control` supports VirtIO and SR-IOV accelerated network
interfaces, in addition to Contrail's traditional TAP interfaces. The hardware
acceleration mode selected for a VM is determined at VM creation time by a
combination of Glance image metadata, VM flavor (instance type) metadata, and
compute node configuration.

#### Glance image metadata

All VM images are assumed to support VirtIO by default. To enable SR-IOV for an
image, mark the with the `agilio.hw_acceleration_features` property. This
property contains a comma-separated set of string tokens representing
acceleration features.

  * The token `SR-IOV` indicates that the image supports SR-IOV direct attach
    to accelerated hardware.
  * For the initial implementation, all other tokens are reserved.
  * Unknown tokens generate a warning.

To mark an image as compatible with SR-IOV hardware acceleration mode:

    glance image-update "$IMAGE_UUID" --property agilio.hw_acceleration_features=SR-IOV

Glance image metadata is also accessible through the Horizon GUI.

#### VM flavor (instance type) metadata

To configure hardware acceleration based on the VM instance type, mark the
instance type with the `agilio:hw_acceleration` extra\_spec. This is
one of the following strings:

  * `on`, indicating that the instance type MUST be accelerated.
  * `SR-IOV`, indicating that the instance type MUST be SR-IOV accelerated.
  * `VirtIO`, indicating that the instance type MUST be VirtIO accelerated.
  * `off`, indicating that the instance type MUST NOT be accelerated.
  * A blank string, indicating a "don't care" condition. This is the default if
    the property value is unset.

Any other property value will generate a warning.

**Example**

Instance type `u1.small` (u for "unaccelerated") could have the extra\_spec
`agilio:hw_acceleration=off`, while instance type `a1.small` could have the
extra\_spec `agilio:hw_acceleration=on`.

To modify VM flavor metadata:

    nova flavor-key "$FLAVOR_UUID" set agilio:hw_acceleration=on

VM flavor metadata is also accessible through the Horizon GUI.

#### Compute node configuration

In `/etc/contrail/vrouter-port-control.conf`, the option
`hw_acceleration_modes` is a comma-separated set of allowed acceleration modes
for this compute node.

  * Default (e.g., if configuration file not present): blank, meaning that the
    node does not support hardware acceleration. (This is equivalent to the
    value `unaccelerated`.)
  * Fabric scripts set the value to `SR-IOV, VirtIO` when installing an
    accelerated compute node.
  * The value can be restricted to just `SR-IOV` or `VirtIO` for testing
    purposes.

Compute nodes not supporting acceleration will generate an error if attempting
to spawn an instance that requires acceleration (e.g., an instance with the the
`agilio:hw_acceleration=on` extra\_spec on its instance type).

Compute nodes supporting acceleration will generate an error if attempting to
spawn an instance that forbids acceleration, OR if attempting to spawn an
instance that permits or requires acceleration but the compute node reaches a
resource limit (e.g., 60 VF limit), or if the SmartNIC driver is deinitialized
or reporting an error condition.

It is possible to set `hw_acceleration_modes` to a mix of accelerated and
unaccelerated modes, e.g., `hw_acceleration_modes = SR-IOV, VirtIO,
unaccelerated`. This allows the system to fall back to creating TAP interfaces
when the 60 VF limit is reached.

**Additional Considerations**

VirtIO instances require the `hw:mem_page_size` extra\_spec (see below under
`virtiorelayd`).  `vrouter-port-control` will signal an error if attempting to
launch a VirtIO-accelerated VM with an instance type that does *not* include
this extra\_spec.

### Diagnosing port plug failures

For the sake of diagnosing port plugging failures, it is important to
understand the steps involved in interface plug/unplug.

`vrouter-port-control` chooses the interface hardware acceleration mode during
the port configuration step (`get_config_vrouter()` in Nova Compute) that
immediately precedes interface plugging. This information is stored in
`/var/lib/netronome/vrouter/vrouter.sqlite3` and retrieved later during the
plug process.

The configuration step also reserves an SR-IOV VF for accelerated interfaces.
Any out-of-VFs condition will be detected during the configuration step. Note
that configuration reserves an SR-IOV VF even for virtio mode ports.

In the case of a virtio accelerated port, configuration will also contact
`virtiorelayd` to perform CPU load balancing across the DPDK forwarding threads
in `virtiorelayd`.

Below is a brief outline of each port type's plug procedure, followed by an
overview of common port plugging diagnostic steps.

#### Plugging unaccelerated ports

1. Create TAP interface.
2. Write JSON summary of port information to agent port database.
   (`/var/lib/control/ports`).
3. Register port with agent via HTTP.
4. Wait for DPDK vRouter socket to appear (if applicable).

#### Plugging SR-IOV accelerated ports

1. Confirm that IOMMU is set properly to support SR-IOV.
2. Allocate a VF. (Normally the configuration step will have already done this,
   but the plug process can also do it if necessary.)
3. Set up representative interface for VF (configure MAC address, admin up,
   etc.)
4. Write JSON summary of port information to agent port database.
5. Register port with agent via HTTP.
6. Wait for interface to appear in firmware VIF table, indicating that the
   agent has fully processed the HTTP request.

#### Plugging virtio accelerated ports

1. Confirm that IOMMU is set properly to support virtio.
2. Allocate a VF. (Normally the configuration step will have already done this,
   but the plug process can also do it if necessary.)
3. Shuffle VF driver attachments to enable the VF for use with DPDK. (When a VF
   is inactive, it will be bound to the `pci-stub` driver. When it is active it
   will be bound to either the `igb_uio` or `vfio` driver.)
4. Set up representative interface for VF (configure MAC address, admin up,
   etc.)
5. Configure `virtiorelayd` to forward traffic on the given VF.
6. Write JSON summary of port information to agent port database.
7. Register port with agent via HTTP.
8. Wait for interface to appear in firmware VIF table, indicating that the
   agent has fully processed the HTTP request.

#### General diagnostic procedure

The OpenStack VM startup process is fairly intricate. Starting a VM with one or
more accelerated port(s) attached spreads messages across three primary log
files:

  * `/var/log/nova/nova-compute.log`
  * `/var/log/contrail/vrouter-port-control.log`
  * `/var/log/contrail/virtiorelayd.log`

Most OpenStack VM startup errors appear in the Horizon GUI as "no valid host
was found." (This rather unhelpful message is due to the `nova-scheduler`
`RetryFilter`, which tends to mask more specific error information.)

To determine why a port plug operation is failing, it is helpful to follow
along in the logs:

1. Determine which compute node is attempting to spawn the VM.
2. VM startup will initially appear in `nova-compute.log`.
3. At the configuration step, messages will appear in
   `vrouter-port-control.log`.
4. If the port is configured in virtio mode, `vrouter-port-control` will
   contact `virtiorelayd` to retrieve CPU load balancing information. In this
   case messages may also appear in `virtiorelayd.log`.
5. Control returns to `nova-compute`, therefore additional messages will now
   appear in `nova-compute.log`.
6. When `nova-compute` plugs the port, messages will again appear in
   `vrouter-port-control.log`.
7. If the port is configured in virtio mode, additional messages should appear
   in `virtiorelayd.log` during the step "Configure `virtiorelayd` to forward
   traffic on the given VF."
8. During HTTP request to the Contrail vRouter agent, messages may appear in
   `/var/log/contrail/contrail-vrouter-agent.log`. (This log file is not listed
   above because it is not typically helpful in debugging accelerated port
   plugging failures.)
9. Control returns to `nova-compute`.

Any exceptions generated during `nova-compute` callouts to
`vrouter-port-control` will appear as a general summary message in
`nova-compute.log`. These messages indicate that something went wrong with the
plug process, but they usually aren't specific enough to perform a full
diagnosis. In this case, look in one of the more specific logs
(`vrouter-port-control.log` or `virtiorelayd.log`).

It is important to note that if no messages make it into a component's log
file, then that component was most likely not invoked. **In particular, if
there are no failure messages in `vrouter-port-control.log` then it is
necessary to look at a higher level of the system to diagnose a failure,**
e.g., `nova-compute`. This point is commonly overlooked in the case of hugepage
configuration errors, which will trigger a `nova-compute` out of memory error
(resulting in UI "no valid host was found") and are not specific to accelerated
vRouter.

One procedure that is helpful is to tail all three log files mentioned above at
once:

    (cd /var/log && tail -Fq nova/nova-compute.log contrail/v*.log)

### Log files for typical plug operations

The following logs have been line wrapped for the sake of presentation. We show
`vrouter-port-control.log` and `virtiorelayd.log`, and omit `nova-compute.log`
for the sake of brevity.

#### Creating a new VM with a virtio mode connection

`nova-compute` calls over to `vrouter-port-control`.

**Configuration step:**

    [2017-02-06 11:51:25,778] DEBUG: vrouter-port-control: image metadata:
    {u'type': u'dict', u'vars': {u'status': u'active', u'name':
     u'Ubuntu nfp_netvf 2016-04-21', u'deleted': False, u'container_format':
     u'bare', u'created_at': u'2017-02-06T16:38:38.671925', u'disk_format':
     u'qcow2', u'updated_at': u'2017-02-06T16:39:21.896743', u'properties': {},
     u'min_disk': 0, u'id': u'2f425d3e-a81c-4075-b7ac-1ae11cbee349',
     u'checksum': u'a8799c84b971820895b6f71c321eb9eb', u'owner':
     u'3d0efc90924f42a9835145a1b581bbc1', u'is_public': True, u'deleted_at':
     None, u'min_ram': 0, u'size': 2965307392}}
    [2017-02-06 11:51:25,778] DEBUG: vrouter-port-control: flavor information:
    {u'type': u'dict', u'vars': {u'nova_object.version': u'1.1',
     u'nova_object.changes': [u'extra_specs'], u'nova_object.name': u'Flavor',
     u'nova_object.data': {u'disabled': False, u'root_gb': 20, u'name':
     u'm1.small.virtio', u'flavorid': u'93d5e981-56ea-4226-b065-ceafb94d46f4',
     u'deleted': False, u'created_at': u'2017-01-18T17:51:07Z',
     u'ephemeral_gb': 0, u'updated_at': None, u'memory_mb': 2048, u'vcpus': 1,
     u'extra_specs': {u'hw:mem_page_size': u'large'}, u'swap': 0,
     u'rxtx_factor': 1.0, u'is_public': True, u'deleted_at': None,
     u'vcpu_weight': 0, u'id': 6}, u'nova_object.namespace': u'nova'}}
    [2017-02-06 11:51:25,780] DEBUG: netronome.vrouter.fallback: ignoring VFs
     in the reserved range (>= 60): 0000:06:0f.4=60, 0000:06:0f.5=61
    [2017-02-06 11:51:25,784] DEBUG: vrouter-port-control: using DSN:
     sqlite+pysqlite:////var/lib/netronome/vrouter/vrouter.sqlite3

`vrouter-port-control` calls over to `virtiorelayd` to retrieve information for
allocating VFs evenly across `virtiorelayd` worker CPUs.

    [2017-02-06 11:51:25,805] DEBUG: netronome.vrouter.vf: ZeroMQ: connecting to
     ipc:///run/virtiorelayd/config
    [2017-02-06 11:51:25,805] INFO: netronome.vrouter.vf: sending ConfigRequest
     to virtiorelayd
    [2017-02-06 11:51:25,805] DEBUG: netronome.vrouter.vf: waiting up to 1m for
     ConfigResponse from virtiorelayd

(No `virtiorelayd` log messages from this operation.)

    [2017-02-06 11:51:25,806] INFO: netronome.vrouter.vf: ConfigResponse: OK

Reserve a VF for the Neutron port that is about to be plugged:

    [2017-02-06 11:51:25,809] DEBUG: netronome.vrouter.vf: allocated VF 0000:06:08.5
     with dimensionless CPU usage 110
    [2017-02-06 11:51:41,369] INFO: netronome.vrouter.vf: allocated VF 0000:06:08.5
     to port d840dd09-e185-420c-9a6e-6995e89f7724 (expires at 2017-02-06T17:51:25Z)
    [2017-02-06 11:51:42,349] DEBUG: netronome.vrouter.fallback: ignoring VFs in
     the reserved range (>= 60): 0000:06:0f.4=60, 0000:06:0f.5=61
    [2017-02-06 11:51:42,353] DEBUG: vrouter-port-control: using DSN:
     sqlite+pysqlite:////var/lib/netronome/vrouter/vrouter.sqlite3

At this point the port has the VF with ID 5, which is accessible on this
machine at PCI address 0000:06:08.5, reserved for a short while.

Back to `nova-compute`.

`nova-compute` continues setting up the VM network interface and eventually
calls `vrouter-port-control` with a plug operation.

**Plug step:**

    [2017-02-06 11:51:42,363] INFO: netronome.vrouter.plug:
    [plugging: d840dd09-e185-420c-9a6e-6995e89f7724] Start of plug operation
    [2017-02-06 11:51:42,364] DEBUG: netronome.vrouter.plug:
    [plugging: d840dd09-e185-420c-9a6e-6995e89f7724] Port is configured for
     plug mode "VirtIO"
    [2017-02-06 11:51:42,368] DEBUG: netronome.vrouter.plug:
    [plugging: d840dd09-e185-420c-9a6e-6995e89f7724] Check that the IOMMU is
     set appropriately for VirtIO plug mode
    [2017-02-06 11:51:42,371] WARNING: netronome.vrouter.plug: Kernel Shared
     Memory (KSM) is enabled on this system. This feature may degrade
     performance when used with VirtIO hardware accelerated networking
    [2017-02-06 11:51:42,371] DEBUG: netronome.vrouter.plug:
    [plugging: d840dd09-e185-420c-9a6e-6995e89f7724] Create VF reservation

Plugging confirms that we are going to use the VF reservation created during
configuration, so make it permanent:

    [2017-02-06 11:51:42,375] INFO: netronome.vrouter.vf: VF 0000:06:08.5
    (port d840dd09-e185-420c-9a6e-6995e89f7724): converted temporary allocation
     to permanent
    [2017-02-06 11:51:42,377] DEBUG: netronome.vrouter.plug:
    [plugging: d840dd09-e185-420c-9a6e-6995e89f7724] Rebind PCIe device 0000:06:08.5
     from pci-stub to igb_uio
    [2017-02-06 11:51:42,377] DEBUG: netronome.vrouter.plug: wrote 19ee 6003 to
     /sys/bus/pci/drivers/igb_uio/new_id
    [2017-02-06 11:51:42,377] INFO: netronome.vrouter.plug: unbinding VF 0000:06:08.5
     from pci-stub
    [2017-02-06 11:51:42,377] INFO: netronome.vrouter.plug: binding VF 0000:06:08.5
     to igb_uio
    [2017-02-06 11:51:42,378] DEBUG: netronome.vrouter.plug:
    [plugging: d840dd09-e185-420c-9a6e-6995e89f7724] Bring up interface: nfp_v0.5
     and set its MAC address to 02:d8:40:dd:09:e1
    [2017-02-06 11:51:42,378] DEBUG: oslo_concurrency.processutils: Running cmd
    (subprocess): ip link set dev nfp_v0.5 address 02:d8:40:dd:09:e1
    [2017-02-06 11:51:42,381] DEBUG: oslo_concurrency.processutils: CMD "ip link
     set dev nfp_v0.5 address 02:d8:40:dd:09:e1" returned: 0 in 0.003s
    [2017-02-06 11:51:42,381] DEBUG: oslo_concurrency.processutils: Running cmd
    (subprocess): ip link set dev nfp_v0.5 up
    [2017-02-06 11:51:42,384] DEBUG: oslo_concurrency.processutils: CMD "ip link
     set dev nfp_v0.5 up" returned: 0 in 0.003s
    [2017-02-06 11:51:42,385] DEBUG: netronome.vrouter.plug:
    [plugging: d840dd09-e185-420c-9a6e-6995e89f7724] Register PCIe device 0000:06:08.5
     with virtiorelayd
    [2017-02-06 11:51:42,385] DEBUG: netronome.vrouter.plug: ZeroMQ: connecting
     to ipc:///run/virtiorelayd/port_control
    [2017-02-06 11:51:42,385] INFO: netronome.vrouter.plug: sending
     PortControlRequest to virtiorelayd: [op=ADD, pci_addr=0000:06:08.5, vf=5]
    [2017-02-06 11:51:42,386] DEBUG: netronome.vrouter.plug: waiting up to 1m
     for PortControlResponse from virtiorelayd

At this point, `virtiorelayd` takes over:

    Feb 06 11:51:42 zmq_port_control:134(handle_PortControlRequest) ?
     PortControlRequest: [op=ADD, pci_addr=0000:06:08.5, vf=5]
    Feb 06 11:51:42 virtio_worker:232(virtio_relay_add_vf2) .
     Got virtio_relay_add_vf2('0000:06:08.5', 5, conditional=true)
    EAL: PCI device 0000:06:08.5 on NUMA socket 0
    EAL:   probe driver: 19ee:6003 rte_nfp_net_pmd
    PMD: nfp_net_init(): VER: 0x300, Maximum supported MTU: 9216
    PMD: nfp_net_init(): CAP: 0x14063f, PROMISC RXCSUM TXCSUM GATHER TSO 
    PMD: nfp_net_init(): max_rx_queues: 1, max_tx_queues: 1
    PMD: nfp_net_init(): port 5 VendorID=0x19ee DeviceID=0x6003 mac=de:9c:74:31:d0:b9
    Feb 06 11:51:42 virtio_worker:268(virtio_relay_add_vf2) ?
     Adding DPDK port 5 ('0000:06:08.5') to virtio 5
    Feb 06 11:51:42 virtio_worker:320(virtio_relay_add_vf2) .
     Not starting VF for relay 5 since virtio not connected
    Feb 06 11:51:42 virtio_worker:326(virtio_relay_add_vf2) ?
     Added dpdk port 5 to relay
    Feb 06 11:51:42 virtio_worker:125(find_vf2virtio_cpu) .
     Using CPU 4 for relay 5 vf2virtio
    Feb 06 11:51:42 virtio_worker:565(worker_func) .
     Worker 4 got signal to update state, active_relays=0x0000003F

Back to `vrouter-port-control`:

    [2017-02-06 11:51:42,402] INFO: netronome.vrouter.plug: PortControlResponse:
     OK
    [2017-02-06 11:51:42,402] DEBUG: netronome.vrouter.plug:
    [plugging: d840dd09-e185-420c-9a6e-6995e89f7724] Write JSON file to vRouter
     port database
    [2017-02-06 11:51:42,403] DEBUG: netronome.vrouter.plug:
    [plugging: d840dd09-e185-420c-9a6e-6995e89f7724] Register interface with
     vRouter agent (via HTTP POST): nfp_v0.5
    [2017-02-06 11:51:42,404] DEBUG: urllib3.util.retry: Converted retries
     value: 0 -> Retry(total=0, connect=None, read=None, redirect=0)
    [2017-02-06 11:51:42,405] INFO: urllib3.connectionpool: Starting new HTTP
     connection (1): localhost
    [2017-02-06 11:51:42,406] DEBUG: urllib3.connectionpool:
    "POST /port HTTP/1.1" 200 2
    [2017-02-06 11:51:42,406] DEBUG: netronome.vrouter.plug: Waiting up to 15s
     for interface nfp_v0.5 to be added to the firmware VIF table
    [2017-02-06 11:51:42,406] DEBUG: netronome.vrouter.plug: Interface nfp_v0.5
     has been added to the firmware VIF table (wait time: 0s)
    [2017-02-06 11:51:42,407] INFO: netronome.vrouter.plug:
    [plugging: d840dd09-e185-420c-9a6e-6995e89f7724] VirtIO plug operation succeeded

**VM startup:**

Back to `nova-compute`. A couple of seconds later the VM launches and connects
to `virtiorelayd`:

    VHOST_CONFIG: new vhost user connection is 132
    VHOST_CONFIG: new device, handle is 5
    VHOST_CONFIG: read message VHOST_USER_GET_FEATURES
    VHOST_CONFIG: read message VHOST_USER_GET_PROTOCOL_FEATURES
    VHOST_CONFIG: read message VHOST_USER_SET_PROTOCOL_FEATURES
    VHOST_CONFIG: read message VHOST_USER_GET_QUEUE_NUM
    VHOST_CONFIG: read message VHOST_USER_SET_OWNER
    VHOST_CONFIG: read message VHOST_USER_GET_FEATURES
    VHOST_CONFIG: read message VHOST_USER_SET_VRING_CALL
    VHOST_CONFIG: vring call idx:0 file:159
    VHOST_CONFIG: read message VHOST_USER_SET_VRING_CALL
    VHOST_CONFIG: vring call idx:1 file:160
    VHOST_CONFIG: read message VHOST_USER_SET_VRING_ENABLE
    VHOST_CONFIG: set queue enable: 1 to qp idx: 0
    Feb 06 11:51:44 virtio_vhostuser:130(virtio_vhostuser_vring_state_change_cb) .
     vring state change on queue_id=0 (enable=1) on relay 5 ('/run/virtiorelayd/vf/5')
    Feb 06 11:51:44 virtio_worker:1114(virtio_relay_vring_state_change) .
     vring state change on queue_id=0 (enable=1) on relay 5, rx_q_bitmap=0x00000001,
     tx_q_bitmap=0x00000000, rx_q_active=1
    VHOST_CONFIG: read message VHOST_USER_SET_VRING_ENABLE
    VHOST_CONFIG: set queue enable: 1 to qp idx: 1
    Feb 06 11:51:44 virtio_vhostuser:130(virtio_vhostuser_vring_state_change_cb) .
     vring state change on queue_id=1 (enable=1) on relay 5 ('/run/virtiorelayd/vf/5')
    Feb 06 11:51:44 virtio_worker:1114(virtio_relay_vring_state_change) .
     vring state change on queue_id=1 (enable=1) on relay 5, rx_q_bitmap=0x00000001,
     tx_q_bitmap=0x00000001, rx_q_active=1
    VHOST_CONFIG: read message VHOST_USER_SET_FEATURES
    VHOST_CONFIG: read message VHOST_USER_SET_MEM_TABLE
    VHOST_CONFIG: mapped region 0 fd:161 to:0x2aae80000000 sz:0x40000000 off:0x0
     align:0x40000000
    VHOST_CONFIG: mapped region 1 fd:162 to:0x2aaec0000000 sz:0x80000000 off:0xc0000
     align:0x40000000
    VHOST_CONFIG: read message VHOST_USER_SET_VRING_NUM
    VHOST_CONFIG: read message VHOST_USER_SET_VRING_BASE
    VHOST_CONFIG: read message VHOST_USER_SET_VRING_ADDR
    VHOST_CONFIG: read message VHOST_USER_SET_VRING_KICK
    VHOST_CONFIG: vring kick idx:0 file:163
    VHOST_CONFIG: virtio is not ready for processing.
    VHOST_CONFIG: read message VHOST_USER_SET_VRING_CALL
    VHOST_CONFIG: vring call idx:0 file:164
    VHOST_CONFIG: read message VHOST_USER_SET_VRING_NUM
    VHOST_CONFIG: read message VHOST_USER_SET_VRING_BASE
    VHOST_CONFIG: read message VHOST_USER_SET_VRING_ADDR
    VHOST_CONFIG: read message VHOST_USER_SET_VRING_KICK
    VHOST_CONFIG: vring kick idx:1 file:159
    VHOST_CONFIG: virtio is now ready for processing.
    Feb 06 11:51:44 virtio_vhostuser:93(virtio_vhostuser_new_device_cb) ?
     new virtio device on '/run/virtiorelayd/vf/5'
    Feb 06 11:51:44 virtio_vhostuser:94(virtio_vhostuser_new_device_cb) .
     numqueues=1
    Feb 06 11:51:44 virtio_worker:926(find_virtio2vf_cpu) . Using CPU 2 for relay 5
     virtio2vf
    Feb 06 11:51:44 virtio_worker:976(virtio_relay_add_virtio) . Adding relay
     for virtio id '5' on CPU 2
    Feb 06 11:51:44 virtio_worker:1011(virtio_relay_add_virtio) . Starting VF
     for relay 5
    Feb 06 11:51:44 virtio_worker:565(worker_func) . Worker 2 got signal to
     update state, active_relays=0x0000003F
    Feb 06 11:51:44 virtio_worker:565(worker_func) . Worker 4 got signal to
     update state, active_relays=0x0000003F
    VHOST_CONFIG: read message VHOST_USER_SET_VRING_CALL
    VHOST_CONFIG: vring call idx:1 file:165
    VHOST_CONFIG: read message VHOST_USER_GET_VRING_BASE

At this point the VM is active and connected to the SmartNIC via virtio.

#### Starting an existing (stopped) VM with a virtio mode connection

**Configuration step:**

    [2017-02-06 12:01:53,369] DEBUG: vrouter-port-control: image metadata:
    {u'type': u'dict', u'vars': {u'min_disk': u'20', u'container_format': u'bare',
     u'min_ram': u'0', u'disk_format': u'vmdk', u'properties': {
     u'base_image_ref': u'061d7d3b-3c26-4006-b771-a89ffed7daee'}}}
    [2017-02-06 12:01:53,369] DEBUG: vrouter-port-control: flavor information:
    {u'type': u'dict', u'vars': {u'nova_object.version': u'1.1',
     u'nova_object.changes': [u'extra_specs'], u'nova_object.name': u'Flavor',
     u'nova_object.data': {u'disabled': False, u'root_gb': 20, u'name':
     u'm1.small.virtio', u'flavorid': u'93d5e981-56ea-4226-b065-ceafb94d46f4',
     u'deleted': False, u'created_at': u'2017-01-18T17:51:07Z',
     u'ephemeral_gb': 0, u'updated_at': None, u'memory_mb': 2048, u'vcpus': 1,
     u'extra_specs': {u'hw:mem_page_size': u'large'}, u'swap': 0,
     u'rxtx_factor': 1.0, u'is_public': True, u'deleted_at': None,
     u'vcpu_weight': 0, u'id': 6}, u'nova_object.namespace': u'nova'}}
    [2017-02-06 12:01:53,371] DEBUG: netronome.vrouter.fallback: ignoring VFs
     in the reserved range (>= 60): 0000:06:0f.4=60, 0000:06:0f.5=61
    [2017-02-06 12:01:53,375] DEBUG: vrouter-port-control: using DSN:
     sqlite+pysqlite:////var/lib/netronome/vrouter/vrouter.sqlite3
    [2017-02-06 12:01:53,387] INFO: netronome.vrouter.vf: VF 0000:06:08.1
    (port a7bf68d9-08eb-4bc7-95f2-77f45f750d1b): converted permanent allocation
     to temporary, now expiring at 2017-02-06 18:01:53.385784

In the current case a VM was starting up again after having been stopped,
therefore it already had a VF reservation in
`/var/lib/netronome/vrouter/vrouter.sqlite3`. Once the VM was reconfigured, the
clock started ticking for this to expire again (hence the words about
converting a permanent allocation to temporary).

**Plug step:**

    [2017-02-06 12:01:54,374] DEBUG: netronome.vrouter.fallback: ignoring VFs
     in the reserved range (>= 60): 0000:06:0f.4=60, 0000:06:0f.5=61
    [2017-02-06 12:01:54,378] DEBUG: vrouter-port-control: using DSN:
     sqlite+pysqlite:////var/lib/netronome/vrouter/vrouter.sqlite3
    [2017-02-06 12:01:54,388] INFO: netronome.vrouter.plug:
    [plugging: a7bf68d9-08eb-4bc7-95f2-77f45f750d1b] Start of plug operation
    [2017-02-06 12:01:54,389] DEBUG: netronome.vrouter.plug:
    [plugging: a7bf68d9-08eb-4bc7-95f2-77f45f750d1b] Port is configured for plug
     mode "VirtIO"
    [2017-02-06 12:01:54,392] DEBUG: netronome.vrouter.plug:
    [plugging: a7bf68d9-08eb-4bc7-95f2-77f45f750d1b] Check that the IOMMU is
     set appropriately for VirtIO plug mode
    [2017-02-06 12:01:54,396] WARNING: netronome.vrouter.plug: Kernel Shared
     Memory (KSM) is enabled on this system. This feature may degrade
     performance when used with VirtIO hardware accelerated networking
    [2017-02-06 12:01:54,396] DEBUG: netronome.vrouter.plug:
    [plugging: a7bf68d9-08eb-4bc7-95f2-77f45f750d1b] Create VF reservation
    [2017-02-06 12:01:54,398] INFO: netronome.vrouter.vf: VF 0000:06:08.1
    (port a7bf68d9-08eb-4bc7-95f2-77f45f750d1b): converted temporary allocation
     to permanent
    [2017-02-06 12:01:54,399] DEBUG: netronome.vrouter.plug:
    [plugging: a7bf68d9-08eb-4bc7-95f2-77f45f750d1b] Rebind PCIe device 0000:06:08.1
     from pci-stub to igb_uio
    [2017-02-06 12:01:54,399] DEBUG: netronome.vrouter.plug: wrote 19ee 6003 to
     /sys/bus/pci/drivers/igb_uio/new_id
    [2017-02-06 12:01:54,399] INFO: netronome.vrouter.plug: VF 0000:06:08.1 is
     already bound to igb_uio; not rebinding
    [2017-02-06 12:01:54,400] DEBUG: netronome.vrouter.plug:
    [plugging: a7bf68d9-08eb-4bc7-95f2-77f45f750d1b] Bring up interface:
     nfp_v0.1 and set its MAC address to 02:a7:bf:68:d9:08
    [2017-02-06 12:01:54,400] DEBUG: oslo_concurrency.processutils: Running cmd
    (subprocess): ip link set dev nfp_v0.1 address 02:a7:bf:68:d9:08
    [2017-02-06 12:01:54,403] DEBUG: oslo_concurrency.processutils: CMD "ip link
     set dev nfp_v0.1 address 02:a7:bf:68:d9:08" returned: 0 in 0.003s
    [2017-02-06 12:01:54,403] DEBUG: oslo_concurrency.processutils: Running cmd
    (subprocess): ip link set dev nfp_v0.1 up
    [2017-02-06 12:01:54,406] DEBUG: oslo_concurrency.processutils: CMD "ip link
     set dev nfp_v0.1 up" returned: 0 in 0.003s
    [2017-02-06 12:01:54,406] DEBUG: netronome.vrouter.plug:
    [plugging: a7bf68d9-08eb-4bc7-95f2-77f45f750d1b] Register PCIe device 0000:06:08.1
     with virtiorelayd
    [2017-02-06 12:01:54,407] DEBUG: netronome.vrouter.plug: ZeroMQ: connecting
     to ipc:///run/virtiorelayd/port_control
    [2017-02-06 12:01:54,407] INFO: netronome.vrouter.plug: sending
     PortControlRequest to virtiorelayd: [op=ADD, pci_addr=0000:06:08.1, vf=1]
    [2017-02-06 12:01:54,407] DEBUG: netronome.vrouter.plug: waiting up to 1m
     for PortControlResponse from virtiorelayd

At this point, `virtiorelayd` takes over:

    Feb 06 12:01:54 zmq_port_control:134(handle_PortControlRequest) ?
     PortControlRequest: [op=ADD, pci_addr=0000:06:08.1, vf=1]
    Feb 06 12:01:54 virtio_worker:232(virtio_relay_add_vf2) . Got
     virtio_relay_add_vf2('0000:06:08.1', 1, conditional=true)
    Feb 06 12:01:54 virtio_worker:247(virtio_relay_add_vf2) ? No action
     required; VF was already properly configured

Back to `vrouter-port-control`:

    [2017-02-06 12:01:54,408] INFO: netronome.vrouter.plug:
     PortControlResponse: OK
    [2017-02-06 12:01:54,408] DEBUG: netronome.vrouter.plug:
    [plugging: a7bf68d9-08eb-4bc7-95f2-77f45f750d1b] Write JSON file to vRouter
     port database
    [2017-02-06 12:01:54,408] DEBUG: netronome.vrouter.plug:
    [plugging: a7bf68d9-08eb-4bc7-95f2-77f45f750d1b] Register interface with
     vRouter agent (via HTTP POST): nfp_v0.1
    [2017-02-06 12:01:54,410] DEBUG: urllib3.util.retry: Converted retries
     value: 0 -> Retry(total=0, connect=None, read=None, redirect=0)
    [2017-02-06 12:01:54,410] INFO: urllib3.connectionpool: Starting new HTTP
     connection (1): localhost
    [2017-02-06 12:01:54,411] DEBUG: urllib3.connectionpool:
    "POST /port HTTP/1.1" 200 2
    [2017-02-06 12:01:54,412] DEBUG: netronome.vrouter.plug: Waiting up to 15s
     for interface nfp_v0.1 to be added to the firmware VIF table
    [2017-02-06 12:01:54,412] DEBUG: netronome.vrouter.plug: Interface nfp_v0.1
     has been added to the firmware VIF table (wait time: 0s)
    [2017-02-06 12:01:54,412] INFO: netronome.vrouter.plug:
    [plugging: a7bf68d9-08eb-4bc7-95f2-77f45f750d1b] VirtIO plug operation succeeded

**VM startup:**

Back to `nova-compute`. A couple of seconds later the VM launches and connects
to `virtiorelayd`:

    VHOST_CONFIG: new vhost user connection is 125
    VHOST_CONFIG: new device, handle is 4
    VHOST_CONFIG: read message VHOST_USER_GET_FEATURES
    VHOST_CONFIG: read message VHOST_USER_GET_PROTOCOL_FEATURES
    VHOST_CONFIG: read message VHOST_USER_SET_PROTOCOL_FEATURES
    VHOST_CONFIG: read message VHOST_USER_GET_QUEUE_NUM
    VHOST_CONFIG: read message VHOST_USER_SET_OWNER
    VHOST_CONFIG: read message VHOST_USER_GET_FEATURES
    VHOST_CONFIG: read message VHOST_USER_SET_VRING_CALL
    VHOST_CONFIG: vring call idx:0 file:126
    VHOST_CONFIG: read message VHOST_USER_SET_VRING_CALL
    VHOST_CONFIG: vring call idx:1 file:127
    VHOST_CONFIG: read message VHOST_USER_SET_VRING_ENABLE
    VHOST_CONFIG: set queue enable: 1 to qp idx: 0
    Feb 06 12:01:56 virtio_vhostuser:130(virtio_vhostuser_vring_state_change_cb) .
     vring state change on queue_id=0 (enable=1) on relay 1 ('/run/virtiorelayd/vf/1')
    Feb 06 12:01:56 virtio_worker:1114(virtio_relay_vring_state_change) .
     vring state change on queue_id=0 (enable=1) on relay 1, rx_q_bitmap=0x00000001,
     tx_q_bitmap=0x00000000, rx_q_active=1
    VHOST_CONFIG: read message VHOST_USER_SET_VRING_ENABLE
    VHOST_CONFIG: set queue enable: 1 to qp idx: 1
    Feb 06 12:01:56 virtio_vhostuser:130(virtio_vhostuser_vring_state_change_cb) .
     vring state change on queue_id=1 (enable=1) on relay 1 ('/run/virtiorelayd/vf/1')
    Feb 06 12:01:56 virtio_worker:1114(virtio_relay_vring_state_change) .
     vring state change on queue_id=1 (enable=1) on relay 1, rx_q_bitmap=0x00000001,
     tx_q_bitmap=0x00000001, rx_q_active=1
    VHOST_CONFIG: read message VHOST_USER_SET_FEATURES
    VHOST_CONFIG: read message VHOST_USER_SET_MEM_TABLE
    VHOST_CONFIG: mapped region 0 fd:128 to:0x2aad00000000 sz:0x40000000 off:0x0
     align:0x40000000
    VHOST_CONFIG: mapped region 1 fd:130 to:0x2aae80000000 sz:0x80000000 off:0xc0000
     align:0x40000000
    VHOST_CONFIG: read message VHOST_USER_SET_VRING_NUM
    VHOST_CONFIG: read message VHOST_USER_SET_VRING_BASE
    VHOST_CONFIG: read message VHOST_USER_SET_VRING_ADDR
    VHOST_CONFIG: read message VHOST_USER_SET_VRING_KICK
    VHOST_CONFIG: vring kick idx:0 file:132
    VHOST_CONFIG: virtio is not ready for processing.
    VHOST_CONFIG: read message VHOST_USER_SET_VRING_CALL
    VHOST_CONFIG: vring call idx:0 file:144
    VHOST_CONFIG: read message VHOST_USER_SET_VRING_NUM
    VHOST_CONFIG: read message VHOST_USER_SET_VRING_BASE
    VHOST_CONFIG: read message VHOST_USER_SET_VRING_ADDR
    VHOST_CONFIG: read message VHOST_USER_SET_VRING_KICK
    VHOST_CONFIG: vring kick idx:1 file:126
    VHOST_CONFIG: virtio is now ready for processing.
    Feb 06 12:01:56 virtio_vhostuser:93(virtio_vhostuser_new_device_cb) ?
     new virtio device on '/run/virtiorelayd/vf/1'
    Feb 06 12:01:56 virtio_vhostuser:94(virtio_vhostuser_new_device_cb) .
     numqueues=1
    Feb 06 12:01:56 virtio_worker:926(find_virtio2vf_cpu) . Using CPU 2 for relay 1
     virtio2vf
    Feb 06 12:01:56 virtio_worker:976(virtio_relay_add_virtio) . Adding relay
     for virtio id '1' on CPU 2
    Feb 06 12:01:56 virtio_worker:1011(virtio_relay_add_virtio) . Starting VF
     for relay 1
    Feb 06 12:01:56 virtio_worker:565(worker_func) . Worker 2 got signal to
     update state, active_relays=0x0000001F
    Feb 06 12:01:56 virtio_worker:565(worker_func) . Worker 4 got signal to
     update state, active_relays=0x0000001F
    VHOST_CONFIG: read message VHOST_USER_SET_VRING_CALL
    VHOST_CONFIG: vring call idx:1 file:145
    VHOST_CONFIG: read message VHOST_USER_GET_VRING_BASE

At this point the VM is active and connected to the SmartNIC via virtio.

## Diagnostics in `vrouter-port-control.log`

Below is a list of diagnostic messages that may be found in
`/var/log/contrail/vrouter-port-control.log`, along with a brief explanation of
each message.

This list does not include messages describing plug step execution (e.g.,
"Write JSON file to vRouter port database" or "Register interface with vRouter
agent (via HTTP POST)"). However, it should cover most other
commonly-encountered messages, and numerous rare messages.

### Image, flavor, and compute node configuration

    Flavor $FLAVOR is missing the 'hw:mem_page_size' extra_spec and cannot be
    used with instances configured for VirtIO hardware acceleration mode
> You attempted to start a virtio-accelerated instance using an instance type
> that does not support hugepages.

    Unable to select a hardware acceleration mode for port $UUID: after filtering on image
    metadata, no eligible modes were found

    Unable to select a hardware acceleration mode for port $UUID: after filtering on
    flavor metadata, no eligible modes were found

    Unable to select a hardware acceleration mode for port $UUID: after filtering on modes
    permitted by the instance virtualization type, no eligible
    modes were found

    Unable to select a hardware acceleration mode for port $UUID: after filtering on modes
    permitted by the vif_type, no eligible modes were found

    Unable to select a hardware acceleration mode for port $UUID: the compute node does
    not support any of the acceleration modes permitted by the instance
> There is a conflict between the instance type (flavor), Glance image
> metadata, configuration in `/etc/contrail/vrouter-port-control.conf`, and what
> hardware is actually installed/configured in the compute node.

    Image has unknown token(s) in 'agilio.hw_acceleration_features' property: ['sriov']

    Unknown value 'SRI-OV' for extra_spec 'agilio:hw_acceleration' in flavor $FLAVOR
> You misspelled SR-IOV.

    Port $UUID with instance virtualization type 'lxc' cannot be hardware accelerated
> Agilio SmartNIC does not support acceleration in containers yet.

### Compute node operational status

    Unable to select a hardware acceleration mode for port $UUID: none of the hardware
    acceleration modes configured for this compute node are operational

    Unable to select a hardware acceleration mode for port $UUID: the compute node
    supports one or more acceleration modes permitted by the instance, but none of the
    supported mode are operational
> Despite their similarity to the configuration conflict messages listed
> above, these messages actually indicate that some system component is
> malfunctioning to create the conflict, rather than it being due to static
> configuration. These messages will likely require a troubleshoot.

    Kernel Shared Memory (KSM) is enabled on this system. This feature may degrade
    performance when used with VirtIO hardware accelerated networking
> `virtiorelayd` works by sharing memory pages between the hypervisor and the
> virtio VMs. KSM de-duplicates memory pages by tracking them in a pair of
> red-black trees. In the context of real-time computing (e.g., many Mpps
> going to/from a VM), KSM makes system performance less predictable. This
> effect is unlikely to be of concern but it is measurable for high enough
> traffic rates, therefore `vrouter-port-control` logs it as a warning.

    Fallback map is empty (is nfp_vrouter.ko loaded?)
> No virtual functions (VFs) were found while attempting to initialize the VF
> pool. This condition will not happen if `nfp_vrouter.ko` is loaded
> according to the normal procedure (using `ns-vrouter-ctl start`).

    VF $PCI_ADDR is marked in-use by port $UUID, but this VF does not exist in the
    fallback map. Was the NFP moved to a different PCIe slot?
> A VF that does not currently exist is marked as being in-use. It would not
> be in-use if it had not previously existed; therefore the message indicates
> that SmartNIC-related PCI resources may have disappeared changed addresses.
> This normally corresponds to physical motion of a card.

    The NFP is reporting an error status
> `/sys/module/nfp_vrouter/control/nfp_status` is reporting a heartbeat message
> timeout. You will most likely need to generate a troubleshoot.

### System configuration problems

    Hardware acceleration is not enabled on this compute node
> `nfp_vrouter.ko` is not active. This condition will not happen if
> `nfp_vrouter.ko` is loaded according to the normal procedure (using
> `ns-vrouter-ctl start`).

    Configuring port $UUID in unaccelerated mode
> The configuration step chose not to accelerate a port that could have
> potentially been accelerated. This is harmless if there is no acceleration
> hardware installed in the system; otherwise it may indicate a
> configuration problem.

    Disabling hardware acceleration for port $UUID because the port was not configured
    before plugging
> You are running accelerated Contrail on a system where the `nova-compute`
> patches required to take advantage of the acceleration code have not been
> properly installed.

    Changed plug mode for port $UUID from $OLD_MODE to $NEW_MODE
> A change in system settings resulted in the configuration step choosing a
> different plug mode when a VM was re-launched, compared to the first time the
> VM started.

    Port $UUID with vif_type 'vhostuser' cannot be hardware accelerated
> Agilio SmartNIC does not support accelerating ports assigned to DPDK
> vRouter. It is a considered a configuration error to have DPDK vRouter and
> the Agilio SmartNIC enabled on the same machine.

    Editing operation resulted in incomplete LibvirtConfigGuestInterface

    format_dom(): TypeError: Argument must be bytes or unicode, got '$TYPE'
> You are running accelerated Contrail on an OpenStack release where the
> acceleration code has not been tested.

    DSN: sqlite+pysqlite:////var/lib/netronome/vrouter/vrouter.sqlite3:
    OperationalError: (sqlite3.OperationalError) unable to open database file

    Cannot write port information: IOError: [Errno 20] Not a directory:
    '/var/lib/contrail/ports'
> Check that the specified path is accessible to the `root` user. These error
> messages likely indicate a problem with your Contrail installation.

### Agent interactions

    POST error: ConnectionError: HTTPConnectionPool(host='localhost', port=9091): Max
    retries exceeded with url: /port

    DELETE error: ConnectionError: HTTPConnectionPool(host='localhost', port=9091): Max
    retries exceeded with url: /port
> Check `contrail-status`; there is likely a problem with the Contrail
> vRouter agent.

    Waiting up to $TIMEOUT for interface $REPRESENTATIVE to be added to the firmware VIF
    table

    Waiting up to $TIMEOUT for interface $REPRESENTATIVE to be removed from the firmware
    VIF table
> `vrouter-port-control` is waiting for an interface plug/unplug operation
> to completely propagate through the Contrail vRouter agent down to the
> SmartNIC.

    Interface $REPRESENTATIVE has been added to the firmware VIF table (wait time:
    $WAIT_TIME)

    Interface $REPRESENTATIVE has been removed from the firmware VIF table (wait time:
    $WAIT_TIME)
> Interface plug/unplug operation has successfully propagated down to the
> SmartNIC.

    Interface $REPRESENTATIVE did not appear in
    /sys/module/nfp_vrouter/control/virtual_vifs_plugged within $TIMEOUT

    Interface $REPRESENTATIVE did not disappear from
    /sys/module/nfp_vrouter/control/virtual_vifs_plugged within $TIMEOUT
> An interface plug/unplug operation did NOT successfully propagate down to
> the SmartNIC. This usually indicates a problem with the agent; otherwise
> the system will require a troubleshoot.

    POST response: Content-Type: text/html; charset=UTF-8
> The agent is actively responding to HTTP requests.

    $DPDK_VROUTER_SOCKET has appeared (wait time: $WAIT_TIME)
> A DPDK vRouter socket was successfully initialized (applies to running
> accelerated vRouter on a system without a SmartNIC).

### `virtiorelayd` interactions

    Allocated VF $PCI_ADDR with dimensionless CPU usage $VALUE
> The system has performed load balancing across `virtiorelayd` CPUs and is
> reporting the results.

    Unable to estimate CPU usage for VF $PCI_ADDR; network performance may be suboptimal
> The system was unable to perform a load balancing operation across
> `virtiorelayd` CPUs and has picked a VF arbitrarily.

    ZeroMQ: connecting to $ENDPOINT
> Preparing to communicate with `virtiorelayd`. A typical value for
> \$ENDPOINT would be `ipc:///run/virtiorelayd/port_control` (although there
> are other endpoints for stats and configuration). The endpoints can be set
> in `/etc/default/virtiorelayd` and `/etc/contrail/vrouter-port-control.conf`.

    Sending PortControlRequest to virtiorelayd

    Waiting up to $TIMEOUT for PortControlResponse from virtiorelayd
> `vrouter-port-control` is communicating with `virtiorelayd`.

    Timeout waiting for PortControlResponse from virtiorelayd
> `virtiorelayd` did not respond to a request within the (configurable)
> timeout period. Typically this means that it is not running.

    Incomplete PortControlResponse
> `virtiorelayd` sent a message that could not be deserialized by the
> Protocol Buffers handler in the `virtiorelayd` client library in
> `vrouter-port-control`. This is extremely unlikely unless you are running a
> mismatched version of `virtiorelayd` and the `vrouter-port-control` code.

### DPDK operations performed on behalf of `virtiorelayd`

    Wrote $PCI_CONFIG_DATA to $NEW_ID_PATH
> The system is preparing for DPDK driver binding (for supporting virtio
> interfaces)

    Binding VF $PCI_ADDR to igb_uio

    Unbinding VF $PCI_ADDR from igb_uio

    VF $PCI_ADDR is already bound to igb_uio; not rebinding
> DPDK driver manipulations required for `virtiorelayd` to function properly.

    VF $PCI_ADDR was bound to $SOME_DRIVER; expected it to be bound to pci-stub instead
> The system was not in the expected state prior to a DPDK driver
> bind/unbind operation. It is possible that some other driver is competing
> with the official SmartNIC drivers for the use of the same resources.

    VF $PCI_ADDR was not bound to any driver
> The system was not in the expected state prior to a DPDK driver
> bind/unbind operation. This is mostly harmless, but it is unusual,
> therefore the code reports it.

    Failed to bind VF $PCI_ADDR to igb_uio

    Failed to unbind VF $PCI_ADDR from igb_uio
> One of the DPDK driver manipulations required for `virtiorelayd` to
> function properly has failed. Check `dmesg`.

### Debug messages

    Ignoring VFs in the reserved range (>= 60): 0000:04:08.4=60, 0000:04:08.5=61
> Virtual functions numbered 60 and above are not available for VM
> acceleration; they are used internally by the acceleration system.

    Using DSN: sqlite+pysqlite:////var/lib/netronome/vrouter/vrouter.sqlite3
> Indicates the location of the `vrouter-port-control` VF and port database.

    Image metadata: $SERIALIZED_PYTHON_STRUCTURE

    Flavor metadata: $SERIALIZED_PYTHON_STRUCTURE
> These messages indicate the image and flavor metadata passed to
> `vrouter-port-control` from `nova-compute`.

    Checking IOMMU for mode: $MODE
> `vrouter-port-control` confirms that the IOMMU is set properly before
> configuring an interface. SR-IOV and virtio accelerated ports have slightly
> different IOMMU requirements.

### Port plug/unplug procedures

    [plugging: $UUID] Start of plug operation

    [unplugging: $UUID] Start of unplug operation
> Marks the start of a plug or unplug procedure.

    [plugging: $UUID] $ACTION

    [unplugging: $UUID] $ACTION

    [cleanup after failure: $UUID] $ACTION
> Informational messages showing each step while running a plug or unplug
> procedure.

    Port is configured for plug mode "$MODE"
> Shows the plug mode configured for a port.

    Exception during plug

    Exception during unplug
> Something went wrong during a plug or unplug procedure.

    Exception during cleanup
> Something went wrong while cleaning up after something else went wrong
> during a plug or unplug procedure.

    One or more steps reporting a recoverable error
> Something went wrong during a plug or unplug procedure, but the code was
> able to recover and finish the procedure successfully. An example of this is
> when the agent is down, but the code is able to access the agent datastore
> (`/var/lib/contrail/ports`) directly.

    Remove record that port was configured in $MODE mode

    Remove VF reservation

    Remove record for port
> Normal cleanup during unplug.

    Port had a plug mode configured, but was never actually plugged

    Port does not appear to be plugged

    Port not found
> Unusual cleanup during unplug. Possibly recovering from a compute node
> crash.

### Virtual function (VF) pool

    Allocated VF $PCI_ADDR to port $UUID (expires at $TIMESTAMP)
> The system has created a temporary VF reservation for the port \$UUID. This
> type of reservation is created during the configuration step.

    Allocated VF $PCI_ADDR to port $UUID (permanent)
> The system has created a permanent VF reservation for the port \$UUID. This
> type of reservation can be created during the plug step, if no prior
> reservation was found.

    VF $PCI_ADDR (port $UUID): converted temporary allocation to permanent
> A VF allocated by the configuration step has been consumed by the plug
> step.

    VF $PCI_ADDR (port $UUID): converted permanent allocation to temporary, now expiring
    at $TIMESTAMP
> A VF that was previously plugged is being reconfigured.

    GC reclaimed VF $PCI_ADDR (cascade from port $UUID)

    GC reclaimed port $UUID (not in /var/lib/contrail/ports)

    GC reclaimed plug mode for $UUID (cascade)

    GC reclaimed VF $PCI_ADDR (expired)

    GC reclaimed bogus VF $PCI_ADDR (expired)
> Cleanup of stale and/or inactive VF reservations. Possibly recovering from
> a compute node crash.

    Port $UUID: concurrent allocation conflict on VF $PCI_ADDR
> The system encountered VF resource allocation contention. This message is
> mostly harmless.

    Port $UUID: too many concurrent allocation conflicts; giving up
> The system encountered a significant amount of VF resource allocation
> contention, leading to an allocation failure. This is an unusual condition
> and may require a troubleshoot or other system diagnostic information
> (e.g., system load/performance counter data).

## `virtiorelayd`
`virtiorelayd` allows SR-IOV virtual functions on a compute node to appear as
VirtIO devices inside VMs.

This program is configured via `/etc/default/virtiorelayd`, and controlled
through the Upstart service `/etc/init/virtiorelayd.conf`. It can be started
and stopped via `service virtiorelayd start`, `service virtiorelayd stop`, etc.

### VirtIO instances must be configured with hugepages

VirtIO instances must be configured to have their memory backed by hugepages.
Configure the compute node for hugepages, and add the `hw:mem_page_size`
extra\_spec to all VM flavors that will be used with VirtIO accelerated
instances.

To configure a VM flavor to use hugepage-backed memory:

    nova flavor-key "$FLAVOR_UUID" set hw:mem_page_size=large

Supported values for `hw:mem_page_size` with VirtIO acceleration are `large`,
`2M`, and `1G`. If you configure a flavor with a specific page size (e.g., 1G),
VMs using the flavor will not be able to launch on a compute node that is
configured with a different page size.

Use of 1G hugepages is preferred for high performance network applications
since they reduce TLB churn (although this effect is probably marginal in most
cases). Note however that using 1G hugepages may put a lower bound on the VM
memory size, e.g., 2G.

**Technical Note**

The technical requirement here is that `virtiorelayd` requires one or more
hugepages allocated to the VM in order for it to perform I/O into the VM, since
VirtIO vhost-user mode communicates using shared hugepages. Due to the way
`nova-compute` allocates instance memory, it is simplest to back the VM's
entire memory space with hugepages. (Doing this is generally considered a
performance optimization anyway.)

### Configuration

The following settings are all found in `/etc/default/virtiorelayd`.

#### VIRTIORELAYD_ENABLE

Set this to `false` to disable `virtiorelayd`. (Prevents creation of new
VirtIO-accelerated VMs, and prevents existing VirtIO-accelerated VMs from
processing network traffic.)

#### VIRTIORELAYD_CPU_MASK

This setting contains a list of CPUs to use for worker threads. It can be
specified as either a comma-separated list (2,4,6,8) or as a hex bitmap.

When setting `VIRTIORELAYD_CPU_MASK`, to obtain good VirtIO performance it is
crucial to take into account the system's hyperthreading settings and NUMA
topology.

Attempting to run `virtiorelayd` on CPU 0 will result in an error message.

#### VIRTIORELAYD_HUGEPAGE_MEMORY_SIZE

This setting specifies the amount of memory to allocate to huge pages for DPDK
(512M, 64G, etc).

If this is blank, virtiorelayd startup will not touch the system huge page
settings, and the administrator is responsible for allocating and mounting them
(e.g., via kernel command line)

This must be tuned on a system-by-system basis. Since the VMs used in
conjunction with `virtiorelayd` must have their memory backed by hugepages, we
recommend setting `VIRTIORELAYD_HUGEPAGE_MEMORY_SIZE` to as large of a value as
the system will support (typically approximately system memory minus 3GB).

Note that `nova-compute` in OpenStack Kilo does not appear to distribute VMs
evenly between NUMA nodes.

#### VIRTIORELAYD_LOG

This setting specifies the location of the `virtiorelayd` log file. Default:
`/var/log/contrail/virtiorelayd.log`.

#### VIRTIORELAYD_LOG_LEVEL

Specifies the `virtiorelayd` log threshold 0-7 (least to most verbose). The
default value (7) is suitable for initial experimentation with `virtiorelayd`.

### Advanced Configuration

The following settings are also found in `/etc/default/virtiorelayd`. However,
we recommend leaving these set to their default values unless you have a deep
knowledge of `virtiorelayd` internals.

#### VIRTIORELAYD_CPU_PINS

This setting provides fine-grained control over VF to CPU assignments. The
value can be one of the following:

1. The string `auto:combine`, meaning to pin each VF to a specific single
   CPU, based on `VIRTIORELAYD_CPU_MASK`.

2. The string `auto:balance`, meaning to pin each VF to a specific pair of
   CPUs (split between the VM and VF side of the relay), based on
   `VIRTIORELAYD_CPU_MASK`.

3. The string `auto:split`. This is similar to "auto:balance" but allocates
   CPUs in a way that can produce a lopsided work distribution.

4. A semicolon-delimited list of `<vf>:<cpu>[,<cpu>]` strings specifying
   exactly which CPU(s) to use for the specified VFs. Note that since this
   list is semicolon-delimited, it should be enclosed in quotes to prevent
   the shell from interpreting the semicolons as statement separators.

5. A blank string, meaning to use the automatic CPU scheduling policy (no
   pins).

#### VIRTIORELAYD_PID_DIR

Specifies the location of `virtiorelayd.pid`.

#### VIRTIORELAYD_HUGETLBFS_MOUNT_POINT

Specifies the mount path to hugepages for vhostuser communication with VMs.
It is critical that this value matches the value configured for libvirt/QEMU.

#### VIRTIORELAYD_ZMQ_CONFIG_EP

ZeroMQ endpoint used for configuration queries (e.g., for VF load
balancing).

#### VIRTIORELAYD_ZMQ_PORT_CONTROL_EP

ZeroMQ endpoint used to manage the mapping between SR-IOV VFs and worker
threads.

#### VIRTIORELAYD_ZMQ_STATS_EP

ZeroMQ endpoint used to query statistics.

#### VIRTIORELAYD_SOCKET_OWNER, VIRTIORELAYD_SOCKET_GROUP

Unix owner and group for vhostuser sockets.

#### VIRTIORELAYD_SOCKET_DIR

Location of vhostuser sockets.

#### VIRTIORELAYD_SOCKET_FNAME_PATTERN

Used to map worker thread identifiers to vhostuser socket filenames. This
string must contain exactly one occurrence of the pattern `%u`.

#### VIRTIORELAYD_JUMBO

Set this to `false` to disable jumbo frame support. (Normally jumbo frame
support should always be left enabled.)

#### VIRTIORELAYD_BINARY

Specifies an alternate location for the `virtiorelayd` binary.

### Statistics

`virtiorelayd` publishes statistics about the connected VMs and virtual
functions. These may be read with the following command (which requires root
privileges):

    /opt/netronome/libexec/virtiorelayd_stats.py ipc:///run/virtiorelayd/stats

`virtiorelayd_stats.py` takes the following options:

  * `--output-format $FORMAT`: Select an output format. `$FORMAT` can be `flat`
    (the default) or `protobuf` (a more structured format useful for debugging
    the stats engine).

  * `--include-inactive`: Include inactive (not connected or half-connected)
    relays in the output. Default is to suppress such relays.

  * `-z`, `--suppress-zero`: Don't show statistics that are zero (only applies
    to flat output format).

The error message `zmq.error.Again: Resource temporarily unavailable` typically
indicates that `virtiorelayd` is not running, that the calling process lacks
root privileges, or that the statistics IPC endpoint (`ipc:///` URL) was
specified incorrectly.

Typical default (`--output-format=flat`) output for an active relay:

    relay_1.active=True
    relay_1.cpu.vf_to_vm=4
    relay_1.cpu.vm_to_vf=2
    relay_1.vf.pci_addr_str=0000:06:08.1
    relay_1.vf_to_vm.active=True
    relay_1.vf_to_vm.internal_state=DPDK_READY
    relay_1.vf_to_vm.cpu_4.pkts_rx_from_vf=35
    relay_1.vf_to_vm.cpu_4.bytes_rx_from_vf=3444
    relay_1.vf_to_vm.cpu_4.pkts_tx_to_vm=35
    relay_1.vf_to_vm.cpu_4.bytes_tx_to_vm=3444
    relay_1.vf_to_vm.cpu_4.pkts_dropped_vm_queue_full=0
    relay_1.vf_to_vm.cpu_4.pkts_dropped_vm_not_connected=0
    relay_1.vm_to_vf.active=True
    relay_1.vm_to_vf.internal_state=VIRTIO_READY
    relay_1.vm_to_vf.cpu_2.pkts_rx_from_vm=37
    relay_1.vm_to_vf.cpu_2.bytes_rx_from_vm=3579
    relay_1.vm_to_vf.cpu_2.pkts_tx_to_vf=37
    relay_1.vm_to_vf.cpu_2.bytes_tx_to_vf=3579
    relay_1.vm_to_vf.cpu_2.pkts_dropped_vf_queue_full=0
    relay_1.vm_to_vf.cpu_2.pkts_dropped_vf_not_connected=0

Typical `--output-format=protobuf` output for an active relay:

    relay {
      id: 1
      active: true
      cpu {
        vf_to_vm: 4
        vm_to_vf: 2
      }
      vf {
        pci_addr_str: "0000:06:08.1"
      }
      vf_to_vm {
        active: true
        internal_state: "DPDK_READY"
        pkts_rx_from_vf: 35
        bytes_rx_from_vf: 3444
        pkts_tx_to_vm: 35
        bytes_tx_to_vm: 3444
        pkts_dropped_vm_queue_full: 0
        pkts_dropped_vm_not_connected: 0
      }
      vm_to_vf {
        active: true
        internal_state: "VIRTIO_READY"
        pkts_rx_from_vm: 37
        bytes_rx_from_vm: 3579
        pkts_tx_to_vf: 37
        bytes_tx_to_vf: 3579
        pkts_dropped_vf_queue_full: 0
        pkts_dropped_vf_not_connected: 0
      }
    }

Typical default (`--output-format=flat`) output for an inactive relay:

    relay_59.active=False
    relay_59.vf_to_vm.active=False
    relay_59.vf_to_vm.internal_state=DPDK_UNINIT
    relay_59.vm_to_vf.active=False
    relay_59.vm_to_vf.internal_state=VIRTIO_UNINIT

Typical `--output-format=protobuf` output for an inactive relay:

    relay {
      id: 59
      active: false
      vf_to_vm {
        active: false
        internal_state: "DPDK_UNINIT"
      }
      vm_to_vf {
        active: false
        internal_state: "VIRTIO_UNINIT"
      }
    }

For debugging purposes, it is very useful to cross-reference the
`virtiorelayd_stats.py` RX/TX counters with counters inside the VM, and with
the firmware counters described elsewhere in this document.

#### Explanation of individual fields

**id**: Relay number. As of 2017-03-07, the relay number corresponds to the
SR-IOV VF number, but this is likely to change in the future.

**active**: True if the relay is active. This field will always be true unless
you pass the `--include-inactive` command-line flag.

**cpu**:

  * **vf_to_vm**: CPU running the forwarding thread that receives data from the
    VF and sends it up to the VM.

  * **vm_to_vf**: CPU running the forwarding thread that receives data from the
    VM and sends it down to the VF.

**vf_to_vm**: Statistics about the "up" forwarding direction.

  * **active**: True if `virtiorelayd` is connected to the VF and ready to
    receive packets.

  * **pkts_rx_from_vf**: Number of packets received from the VF.

  * **bytes_rx_from_vf**: Number of bytes received from the VF.

  * **pkts_tx_to_vm**: Number of packets sent to the VM. This number should
    always be nearly equal to `pkts_rx_from_vf`, unless there are drops.

  * **bytes_tx_to_vm**: Number of bytes sent to the VM.

  * **pkts_dropped_vm_queue_full**: Number of packets dropped because the VM
    queue was full. Drops here indicate that the VM is not pulling packets off
    the input queue fast enough to keep up with the SmartNIC.

  * **pkts_dropped_vm_not_connected**: Number of packets dropped because the VM
    was not connected yet. Contrail sometimes sends packets as soon as the VF
    side of a connection comes up, before the VM is ready to receive data.
    Under certain conditions, these packets can be dropped.

**vm_to_vf**: Statistics about the "down" forwarding direction.

  * **active**: True if `virtiorelayd` is connected to the VM and ready to
    receive packets.

  * **pkts_rx_from_vm**: Number of packets received from the VM.

  * **bytes_rx_from_vm**: Number of bytes received from the VM.

  * **pkts_tx_to_vf**: Number of packets sent to the VF. This number should
    always be nearly equal to `pkts_rx_from_vm`, unless there are drops.

  * **bytes_tx_to_vf**: Number of bytes sent to the VF.

  * **pkts_dropped_vf_queue_full**: Number of packets dropped because the VM
    sent packets faster than the SmartNIC could process them. Drops here may
    indicate insufficient flow control in the input chain, a.k.a. packet
    blasting.

  * **pkts_dropped_vf_not_connected**: Number of packets dropped because the VF
    was not connected yet. This counter should be zero during normal vRouter
    operation, since the Agilio OpenStack code attaches the VF to
    `virtiorelayd` before the VM starts.

# AVR Troubleshoot Generation
A full Agilio vRouter troubleshoot should be run when providing this should be
run and provided to next the layer of support, in particular Netronome.

A -V Agilio vRouter troubleshoot should be run to when providing information
about the server configuration to provide information needed to performanve tune
server.

To generate an NFP troubleshoot, please follow the instructions below:

/opt/netronome/bin/vrouter_troubleshoot.sh -h

Copyright (C) 2016-2017 Netronome Systems, Inc.

Agilio VRouter troubleshooting utility gathers information about the Contrail
vRouter System and the Agilio vRouter Offloads which aids in troubleshooting.

When no options or -X option is specified the troubleshoot will be a full troubleshoot
that is destructive, takes about 45 minutes to run and requires a system reboot when
finished. All other options are non-destructive.

When the -V option is specified the troubleshoot will be just an Agilio vRotuer
troubleshoot which gives information about the compute node without pull the lower
level NFP chip portions of the a full troubleshoot.

If you are unable to reboot the system the -V option is the recommended troubleshoot
to provide to support team.

Usage: /opt/netronome/bin/vrouter_troubleshoot.sh [OPTIONS]

No options:
  Run full Agilio vRouter troubleshoot and write information to disk (destructive)
  (Use No options if support asks for a full troubleshoot)
Options:

 -X   Run full Agilio vRouter troubleshoot and print to stdout (destructive)

 -V   Run full Agilio vRouter troubleshoot but suppress the destructive portion and write information to disk
      (If in doubt then use this option)

 -b   Display the Agilio vRouter syslog

 -c   Display the Agilio vRouter configuration

 -C   Display Agilio vRouter counters

 -d   Display Contrail vRouter dmesg

 -D   Display Agilio vRouter offload counters

 -e   Display Contrail vRouter host dropstats

 -f   Never prompt for destructive operations

 -n   Display Agilio vRouter NFP troubleshoot

 -p   Display Agilio vRouter portinfo information

 -r   Display Agilio vRouter VirtIO relayd statistics

 -R   Display Agilio vRouter current health

 -s   Display Agilio vRouter Server information

 -t   Display Agilio vRouter tuning information

 -v   Display Agilio vRouter software versions

Other options:

 -h       This help message

# Appendix
## A day in the life of a packet and AVR counters
In this section, we present an overview of the basic packet processing performed
by the SmartNIC in each direction, from wire and host.

For sake of simplicity, we assume there is no ECMP and mirroring.

We also assume flow action is FORWARD if the flow lookup succeeds.

During the establishment of a TCP connection, SmartNIC makes sure that any
TCP packet marked with SYN flags is sent to the kernel vRouter module via the
fallback channel so that the vRouter agent is notified of a new flow and the
its TCP connection state. When a TCP FIN/RST is received, SmartNIC sends those
packets to the vRouter kernel module as well. Additionally, SmartNIC  sets the
state of the corresponding flow on the NFP to *disabled* and from that point on 
sends any further packets for that flow to the vRouter kernel module.

For UDP streams, the first packet will be sent to the vRouter kernel module upon
a flow lookup miss, enabling the vRouter agent to create a flow entry which will
then be programmed on the SmartNIC as well.

For both TCP and UDP flows, the SmartNIC keeps per flow traffic statistics and
periodically updates the corresponding per flow traffic statistics in the
vRouter kernel flow table so that the vRouter agent can correctly decided when
to time flows out due to inactivity.
![Processing a packet received from wire](./images/FromWirePktProc1.png)

![Processing a packet received from wire - cont.](./images/FromWirePktProc2.png)

![Processing a packet received from local VM](./images/FromHostPktProc1.png)

![Processing a packet received from local VM -cont.](./images/FromHostPktProc2.png)

![Processing a packet received from local VM -cont.](./images/FromHostPktProc3.png)

## nfp_vrouter Kernel Module Error Messages

The following is a description of possible error messages that could be logged to
syslog by the nfp_vrouter kernel module.

### System startup/device access related error messages

The below messages indicate fatal errors initializing nfp_vrouter driver and/or firmware.

    Offload register failed
    Cannot open NFP device
    Could not initialize XXX...
    vr_table_reset(): timeout waiting for vnid_table_init
    Could not reset flow table.
    Could not open fat_flow_ports_tbl
    Could not open fat_flow_other_protos_tbl
    Failed to open NFP LPM lib handle
    LPM thread creation failed
    Failed to open NFP CRC lib handle

Error messages like the below are not expected, and indicate that nfp_vrouter offload driver could not access memory on the NFP to manipulate firmware tables.  The messages below will specify the table in question and will be preceded by function and line number information to assist in troubleshooting.

    XXX:XXX Error reading entry from offload XXX...
    XXX:XXX Error writing entry to offload XXX...

The below indicate errors in setting promiscous mode (full fallback mode).

    Couldn't set promiscuous mode, phy_to_vifidx_tbl failure.
    Couldn't set promiscuous mode, vf_to_vifidx_tbl failure.
    Couldn't reset promiscuous mode, error writing phy_to_vifidx
    Couldn't reset promiscuous mode, error writing vf_to_vifidx

### Table add parameter error messages

nfp_vrouter firmware supports a subset of the modes that standard Linux bonding driver supports.  The below messages will be reported if an unsupported bonding mode is configured.  These will prevent a physical vif interface from being added to vRouter.

    Unsupported bonding mode XXX...
    Unsupported bonding xmit policy XXX...
    Unsupported number of bond slaves XXX...

The below error messages likely indicate that a non-accelerated interface was attempted to be added to bond.

    NBI port not found on slave
    vif_idx not found when updating bond

The below are input parameter related error messages when adding or reading vifs.  These would generally result in the failure to add or read a vif interface.

    Unable to allocate vif
    Physical interface index out of range
    Error adding Fallback interface XXX...
    VF num XXX is out of valid range [0,XXX...
    Error adding Fallback interface XXX...
    wrong port type XXX...
    Reached max virtual intf's with VFs.
    offload_vif_vrf_get: Invalid vlan id:
    offload_vif_vrf_get: Invalid vif_index:XXX...

The below are input parameter related error messages when adding nexthops.

    Couldn't access component nexthop XXX...
    Couldn't access active component nexthop XXX...
    oif idx %d out of range for nh type XXX...

### L2/Routing table related messages

The following messages indicate that the firmware route table is at capacity.  The system will now be sending all L3 traffic to fallback.

    nfplpm_generate_lpmv4_trie failed !
    nfplpm_commit_lpmv4_trie failed !
    nfplpm_generate_lpmv6_trie failed !
    nfplpm_commit_lpmv6_trie failed !
    L3 traffic will now fallback to host!

The following error messages indicate various errors adding or deleting L2/L3 entries.

    failed to allocate a new IPv4 route
    failed to allocate a mapping entry index for IPv4 route
    failed to allocate a mapping entry index for duplicated IPv4 route
    failed to create mapping entry for duplicate route
    failed to add a new IPv4 route to routes set
    bad prefix skipped XXX...
    failed to allocate a new IPv6 route
    failed to allocate a mapping entry for IPv6 route
    failed to create mapping entry
    failed to update mapping entry XXX...
    failed to allocate a mapping entry index for duplicated IPv6 route
    failed to create mapping entry for duplicate IPv6 route
    failed to add a new IPv6 route to routes set
    Error adding L2 entry for XXX...
    Failed to remove the IPv4 route
    Failed to remove the IPv6 route
    Error deleting L2 entry for XXX...
    LPM thread function was called but lpm_asynch = XXX...
    V4 nfplpm_copy_routes failed !
    V6 nfplpm_copy_routes failed !
    Error reading hash table at pos XXX...

### Flow update related error messages
The following indicate failure to allocate messaging resources to program flow on NFP.

    offload_flow_meta_data_set() Couldn't get cmsg cfg agent
    offload_flow_meta_data_set(): mem alloc failed for cmsg

### stats related error messages

The following indicate errors updating vRouter stats with pkts that had been offloaded.  vif, vrtstats or dropstats may be inaccurate if these messages are seen.

    Parameter error in offload_interface_update()...
    Bad parameter in offload_dropstats_update()...

The following indicate errors reading NFP tables for debugfs dumps.

    Failed to allocate memory for ti
    Failed to allocate cpp area for sym XXX...
