---
description: >-
  Connect a local network to RADIUSaaS with an IPsec (IKEv2) tunnel, so that
  your RADIUS clients reach the RADIUS server over RADIUS/UDP.
---

# IPsec

This guide uses the following example values. See [Address plan](./#address-plan) for the rules.

| Purpose                                         | Example                           |
| ----------------------------------------------- | --------------------------------- |
| RADIUSaaS tunnel address on main                | `169.254.100.5/30`                |
| Your gateway's tunnel address towards main      | `169.254.100.6/30`                |
| RADIUSaaS tunnel address on secondary           | `169.254.100.9/30`                |
| Your gateway's tunnel address towards secondary | `169.254.100.10/30`               |
| Service address (only with one service address) | `169.254.200.1`                   |
| Your local network                              | `10.20.0.0/24`                    |
| Your gateway's public IPv4 address              | `203.0.113.10`                    |
| Local IKE identity (RADIUSaaS)                  | `radiusaas-main.contosogroup.com` |
| Remote IKE identity (your gateway)              | `hq-gw.contosogroup.com`          |

You only need the secondary and service address values if the connection runs on several instances. See [Use several instances](ipsec.md#use-several-instances).

{% hint style="info" %}
Your gateway must support IKEv2. Some routers only offer IKEv1 for IPsec. Use [WireGuard](wireguard.md) with these routers.
{% endhint %}

## Prepare the pre-shared key and identities

An IPsec connection is authenticated with a pre-shared key (PSK) and two IKE identities.

* **Pre-shared key:** use a long random key, distinct per site. When your gateway dials the instance, it must be at least 20 characters, because it's the only thing that identifies your gateway. For example:

  ```bash
  openssl rand -base64 32
  ```
* **Local IKE identity:** the identity of RADIUSaaS, for example `radiusaas-main.contosogroup.com`.
* **Remote IKE identity:** the identity of your gateway, for example `hq-gw.contosogroup.com`.

{% hint style="warning" %}
The portal stores the pre-shared key as a secret. Keep it in a safe place until you've configured your gateway, and use a different key for every connection.
{% endhint %}

## Choose how the tunnel is set up

| Connection setup                    | Requirements                                                                                                                                                                                                                                                                                                         |
| ----------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **The instance dials your gateway** | Your IPsec gateway needs a public IPv4 address reachable on UDP `500` and `4500`. Nothing has to be opened towards the instance.                                                                                                                                                                                      |
| **Your gateway dials the instance** | Your gateway initiates the IKEv2 tunnel to the instance's public IP address on UDP `500` and `4500`. The instance recognises your gateway by the remote IKE identity and the pre-shared key alone. Enable dead peer detection or keepalives on your side so the tunnel stays up while idle. Use this setup if your gateway has no public IPv4 address. |

## Create the connection in the portal

1. Open **Connectivity → Local Network Connections**, click **Add connection** and choose **IPsec**.
2. **General**: enter a **Name**, for example `Headquarters`. The connection ID is generated from this name and can't be changed later.
3. **Tunnel**: these are the values for the main instance.
   * **Tunnel address on main**: the RADIUSaaS tunnel address as a `/30` or `/31`, for example `169.254.100.5/30`. It must be unique per connection.
   * **Connection setup**: **The instance dials your gateway** or **Your gateway dials the instance**. For **Your gateway dials the instance**, the text below the option shows the instance's public IP address to point your gateway at, for example `198.51.100.10`.
   * **Remote gateway address**: only for **The instance dials your gateway**. The public IPv4 address of your IPsec gateway, for example `203.0.113.10`.
   * **Pre-shared key (PSK)**: the IKEv2 pre-shared key of this connection.
   * **Local IKE identity on main**: the identity of RADIUSaaS, for example `radiusaas-main.contosogroup.com`.
   * **Remote IKE identity**: the identity of your gateway, for example `hq-gw.contosogroup.com`.
   * **IKE proposals**: the IKE (phase 1) algorithms. The default is `aes256-sha256-modp2048`.
   * **ESP proposals**: the ESP (phase 2) algorithms. The default is `aes256-sha256`.
   * **MTU**: keep the default of `1420` unless your uplink requires a smaller value.
4. **Routing**:
   * **Customer subnets**: the IPv4 networks of your RADIUS clients, comma-separated, for example `10.20.0.0/24`.
5. **Instances**: choose **One instance** and select the instance, or use several instances as described in [Use several instances](ipsec.md#use-several-instances).
6. Click **Add**.

<figure><img src="../../../.gitbook/assets/lnc-ipsec-tunnel.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/lnc-ipsec-routing.png" alt=""><figcaption></figcaption></figure>

{% hint style="warning" %}
RADIUS over UDP requires your gateway to fragment IP packets before encrypting them (pre-fragmentation on the tunnel interface).
{% endhint %}

<!-- TODO reviewer: the portal shows the pre-fragmentation note only for "Your gateway dials the instance". Confirm that it applies to both connection setups. -->

## Use several instances

A connection can run on several instances. Your site then holds one tunnel per instance, and you choose who switches between them when one fails.

| Instance option                                            | Your RADIUS clients send to                                  |
| ---------------------------------------------------------- | ------------------------------------------------------------ |
| **One instance**                                           | The instance's tunnel address                                |
| **Several instances, RADIUS clients fail over themselves** | Every instance's tunnel address, as primary, secondary, etc. |
| **Several instances, one service address**                 | One service address                                          |

For IPsec, all three options are available with both connection setups.

### Instances and their material

Tick every instance the connection should run on. The main instance uses the tunnel address and key material from the **Tunnel** step. For every other instance, fill in:

* **Tunnel address on …** (required): this instance's own `/30` or `/31`, for example `169.254.100.9/30`. It must be distinct from the tunnel networks on the other instances, because all tunnels are up at the same time.
* **Local IKE identity on …** (optional): set it when your gateway tells connections apart by identity rather than by peer address.

### Several instances, RADIUS clients fail over themselves

Each instance has its own tunnel address. Below the instance list, the wizard shows the **RADIUS server addresses for your clients**. Enter them on each RADIUS client as its server list, in the order the site should prefer. The connection details list them again. Failover uses the RADIUS clients' own timeouts, and your gateway only needs one plain route per tunnel.

<figure><img src="../../../.gitbook/assets/lnc-ipsec-failover.png" alt=""><figcaption></figcaption></figure>

### Several instances, one service address

Every selected instance carries the same extra address. Your RADIUS clients know only this one server, and your gateway decides by route metric which tunnel carries it.

* **Service address** (required): one IPv4 host address, for example `169.254.200.1`. RADIUSaaS installs it as `/32` on every instance, next to the instance's tunnel address. It must lie outside the tunnel networks and your customer subnets.

Give the tunnel to the instance nearest to your site the best route metric, for example `10` for the nearest instance, then `20` and `30` for the others.

{% hint style="warning" %}
This option works with route-based IPsec (VTI or xfrm interface) and dead peer detection: when dead peer detection takes a tunnel down, its route goes with it. Policy-based IPsec can't carry the same `/32` in the traffic selectors of several tunnels.
{% endhint %}

<figure><img src="../../../.gitbook/assets/lnc-ipsec-service-address.png" alt=""><figcaption></figcaption></figure>

## Configure your gateway

Configure an IKEv2 tunnel on your gateway that matches the connection in the portal:

| Setting on your gateway | Value                                                                                                     |
| ----------------------- | --------------------------------------------------------------------------------------------------------- |
| IKE version             | IKEv2                                                                                                     |
| Remote peer             | The instance's public IP address, for example `198.51.100.10`                                             |
| Authentication          | Pre-shared key, same as in the portal                                                                     |
| Local identity          | The portal's **Remote IKE identity**, for example `hq-gw.contosogroup.com`                                |
| Remote identity         | The portal's **Local IKE identity**, for example `radiusaas-main.contosogroup.com`                        |
| IKE (phase 1)           | Same as **IKE proposals**. Default: AES-256, SHA-256, DH group 14 (`modp2048`)                            |
| ESP (phase 2)           | Same as **ESP proposals**. Default: AES-256, SHA-256                                                      |
| Local network           | Your customer subnets, for example `10.20.0.0/24`                                                         |
| Remote network          | The RADIUSaaS tunnel address as `/32`, for example `169.254.100.5/32`, plus the service address if you use one |
| Dead peer detection     | Enabled. Required for **Your gateway dials the instance** (or keepalives) and for **one service address** |

* **The instance dials your gateway:** allow UDP `500` and `4500` from the instance to your gateway, and let your gateway respond to the instance.
* **Your gateway dials the instance:** your gateway initiates the tunnel to the instance on UDP `500` and `4500`. Enable dead peer detection or keepalives so the tunnel stays up while idle.
* **Route-based IPsec:** if your gateway uses a tunnel interface (VTI or xfrm), give it your gateway's tunnel address, for example `169.254.100.6/30`, and route the RADIUSaaS addresses through it.

Your gateway also needs to:

* Send only traffic for the RADIUSaaS addresses (tunnel addresses, and the service address if used) through the tunnel.
* Forward RADIUS traffic from your RADIUS clients to these addresses on UDP `1812` and `1813`.
* Fragment packets before encrypting them (pre-fragmentation on the tunnel interface).
* Not apply NAT to this traffic.

If the gateway isn't the default gateway of your RADIUS clients, add a route for the RADIUSaaS addresses via the gateway's LAN address on their default gateway.

### Several instances

* **RADIUS clients fail over themselves:** create one tunnel per instance, each to that instance's public IP address and with that instance's tunnel address as remote network. All tunnels use the same pre-shared key and the same remote IKE identity. If you set a separate **Local IKE identity** for an instance, use it as the remote identity of that tunnel.
* **One service address:** create one route-based tunnel per instance and enable dead peer detection. Route the service address through every tunnel interface, with the best metric on the tunnel to the nearest instance, for example `10`, then `20` and `30`.

## Enable and test

1. Under [RADIUS connectivity](./#radius-connectivity), tick the connection and click **Save selection**.
2. On your RADIUS clients, add RADIUSaaS as RADIUS server with UDP port `1812` (and `1813` for accounting), connection mode **RADIUS** (not RadSec), and the shared secret from **Connectivity → Server Settings**, section **RADIUS / UDP**. As server address, use:
   * **One instance:** the RADIUSaaS tunnel address, for example `169.254.100.5`.
   * **RADIUS clients fail over themselves:** every instance's tunnel address in your preferred order, for example `169.254.100.5`, then `169.254.100.9`.
   * **One service address:** the service address, for example `169.254.200.1`.
3. On your gateway, check that the IKE and IPsec security associations are established for every tunnel. Under RADIUS connectivity, the connection's status shouldn't show **Down**.
4. Authenticate a client, then check the [Logs](../../insights/log.md) in the admin portal. The request shows the RADIUS client's local address as **Client-IP-Address**, for example `10.20.0.15`.

{% hint style="info" %}
**Tunnel doesn't come up:** check the pre-shared key, both IKE identities, the IKE and ESP proposals, that UDP `500` and `4500` are open, and that the connection is selected under RADIUS connectivity.

**Tunnel is up, but no RADIUS reply:** check that the RADIUS client's network is in **Customer subnets**, that the traffic selectors match, that the RADIUS client's traffic for the RADIUSaaS address reaches the gateway, that pre-fragmentation is enabled, that no NAT is applied, and that the shared secret matches the one under **Server Settings → RADIUS / UDP**.
{% endhint %}
