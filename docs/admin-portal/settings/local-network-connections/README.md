---
description: >-
  Connect your local networks to RADIUSaaS through encrypted tunnels and send
  RADIUS/UDP traffic straight to the RADIUS server.
---

# Local Network Connections

<figure><img src="../../../.gitbook/assets/lnc-overview.png" alt=""><figcaption></figcaption></figure>

## Overview

**Local Network Connections** links your local networks to RADIUSaaS through encrypted **WireGuard** or **IPsec** tunnels. Your RADIUS clients (access points, switches, VPN gateways) send plain RADIUS/UDP through the tunnel directly to the RADIUS server, without a [RADIUS proxy](../settings-proxy.md). The tunnel encrypts the traffic, and your RADIUS clients keep their local IP addresses.

<!-- TODO reviewer: the portal's intro also says that Local Network Connections let SCEPman SaaS connect to your HSMs, on-premises or in another cloud. This page only covers RADIUS. Should the HSM use be documented here or on a SCEPman SaaS page? -->

The page has two sections:

* **RADIUS connectivity**: choose which connections carry RADIUS/UDP traffic to the RADIUS server.
* **Connections**: add, inspect, edit and delete tunnels.

The counters at the top show the number of configured connections, the number of routed customer subnets, and the available tunnel types.

{% hint style="info" %}
The tunnel always ends on a gateway in your network, for example your router or firewall. Access points and switches usually can't build a site-to-site tunnel themselves. For example, Cisco Meraki MR access points and MS switches only build tunnels to other Meraki devices. Your RADIUS clients send their requests to the gateway, and the gateway forwards them through the tunnel.
{% endhint %}

## RADIUS connectivity

RADIUS/UDP traffic reaches the RADIUS server directly through the connections you select here. If nothing is selected, the gateway is disabled.

1. Tick the connections whose RADIUS clients may reach the RADIUS server.
2. Click **Save**.

The badges next to the heading show how many connections are enabled, for example **6/6 Enabled**, and how many of them are down, for example **3 of 6 down**. Each connection shows its status next to its name: **Up**, **Down** or **No monitor data**. In the connection list, a selected connection is marked **RADIUS**.

{% hint style="warning" %}
A connection in the selection can't be deleted. Remove it from the selection and save first.
{% endhint %}

### Public RADIUS endpoint

By default, RADIUS answers on the public address of every instance: RadSec, RADIUS/UDP and RadSec proxies. Switch **Public RADIUS endpoint** off to accept RADIUS only through the connections selected under RADIUS connectivity, then click **Save**.

Before you switch it off, make sure that:

* Every instance has at least one selected connection.
* No RadSec proxy is in use.

## Connections

The list shows each connection's type, name and connection ID, the instances it runs on, its endpoint, and its customer subnets. Use the search field to filter the list. Expand a row to see the connection details, for example for a WireGuard connection:

* **Tunnel**: connection ID, slot, connection setup, instances, and per instance the listen port, the tunnel address and the RADIUSaaS **WireGuard public key**. Enter that public key on your gateway as the public key of this peer.
* **Routing**: the peer public key, the peer endpoint and the customer subnets.

<figure><img src="../../../.gitbook/assets/lnc-connection-details.png" alt=""><figcaption></figcaption></figure>

### Address plan

Each connection needs its own tunnel address. Use a `/30` (or `/31`) from one of the allowed ranges. RADIUSaaS takes one address of the `/30`, and your gateway takes the other.

| Purpose                       | Example            |
| ----------------------------- | ------------------ |
| Transfer network              | `169.254.100.4/30` |
| RADIUSaaS tunnel address      | `169.254.100.5/30` |
| Your gateway's tunnel address | `169.254.100.6/30` |
| Your local network            | `10.20.0.0/24`     |

* Allowed ranges for the tunnel address are `169.254.0.0/16`, `192.168.0.0/16` and `172.16.0.0/12`. The transfer network must not overlap with any of your local networks.
* If a connection runs on several instances, each instance needs its own `/30`, for example `169.254.100.8/30` for the second instance. A service address, if used, must lie outside all tunnel networks and customer subnets.
* Your gateway routes only the RADIUSaaS addresses (for example `169.254.100.5/32`) through the tunnel.
* Your RADIUS clients use the RADIUSaaS tunnel address as their RADIUS server: `169.254.100.5`, UDP port `1812` for authentication and `1813` for accounting, with the shared secret from [**Server Settings**](../settings-server.md), section **RADIUS / UDP**. With several instances, they use every instance's tunnel address or one service address, depending on the instance option.
* Enter the networks your RADIUS clients are in as **Customer subnets**. RADIUSaaS routes its replies to these subnets through the tunnel, so don't apply NAT between your RADIUS clients and RADIUSaaS.

### Instances

On a tenant with several RADIUSaaS instances, the **Instances** step of the wizard defines where a connection runs.

| Option                                                     | How it works                                                                                                                                                                                       |
| ---------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **One instance**                                           | The connection exists on a single instance, and your site holds one tunnel. Moving it to another instance later is a change in the portal and on your gateway.                                     |
| **Several instances, RADIUS clients fail over themselves** | Each instance has its own tunnel address. You enter every address as a server on your RADIUS clients (primary, secondary, and so on). Failover uses the clients' own timeouts. Your gateway needs one plain route per tunnel. |
| **Several instances, one service address**                 | Every selected instance carries the same extra address. Your RADIUS clients know one server. Your gateway decides by route metric which tunnel carries it, and has to detect a dead tunnel itself. |

With several instances, your site holds one tunnel per instance. The **Tunnel** step holds the values for the main instance. Under **Instances and their material**, you enter what differs on the other instances, such as each instance's own tunnel address. Which options are available, and what you enter per instance, depends on the tunnel type and connection setup. See [WireGuard](wireguard.md#use-several-instances) and [IPsec](ipsec.md#use-several-instances).

<figure><img src="../../../.gitbook/assets/lnc-instances.png" alt=""><figcaption></figcaption></figure>

### Add a connection

Click **Add connection** and choose the tunnel type:

* **WireGuard**: connect a local network over a WireGuard tunnel. Either the instance dials the public endpoint of your gateway, or your gateway dials a listen port on the instance. See [WireGuard](wireguard.md).
* **IPsec**: connect a local network over an IPsec (IKEv2) tunnel. Either the instance dials your on-premises gateway, or your gateway dials the instance. The tunnel is identified by IKE identities and a pre-shared key. See [IPsec](ipsec.md).

<figure><img src="../../../.gitbook/assets/lnc-add-connection.png" alt=""><figcaption></figcaption></figure>

The wizard has four steps: **General**, **Tunnel**, **Routing** and **Instances**. After you add the connection, select it under [RADIUS connectivity](./#radius-connectivity) and point your RADIUS clients at the RADIUSaaS tunnel address.

### Edit a connection

Click the pencil icon to change a connection, for example to replace a key or add a customer subnet. The connection ID is generated from the name when you create the connection and can't be changed later.

### Delete a connection

If the connection is selected under [RADIUS connectivity](./#radius-connectivity), remove it from the selection first. Then click the bin icon and confirm. This tears down the tunnel, and RADIUS clients behind it can no longer reach the RADIUS server through it.
