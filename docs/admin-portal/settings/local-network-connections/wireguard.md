---
description: >-
  Connect a local network to RADIUSaaS with a WireGuard tunnel, so that your
  RADIUS clients reach the RADIUS server over RADIUS/UDP.
---

# WireGuard

This guide uses the following example values. See [Address plan](./#address-plan) for the rules.

| Purpose                                          | Example              |
| ------------------------------------------------ | -------------------- |
| RADIUSaaS tunnel address on main                 | `169.254.100.5/30`   |
| Your gateway's tunnel address towards main       | `169.254.100.6/30`   |
| RADIUSaaS tunnel address on secondary            | `169.254.100.9/30`   |
| Your gateway's tunnel address towards secondary  | `169.254.100.10/30`  |
| Service address (only with one service address)  | `169.254.200.1`      |
| Your local network                               | `10.20.0.0/24`       |
| Your gateway's public endpoint                   | `203.0.113.20:51820` |

You only need the secondary and service address values if the connection runs on several instances. See [Use several instances](wireguard.md#use-several-instances).

## Prepare the keys

A WireGuard connection uses one key pair for RADIUSaaS and one for your gateway.

* **RADIUSaaS key pair:** click **Generate key pair** in the wizard. The portal fills in the private key and shows the matching public key. You can also enter a private key that you created yourself.
* **Your gateway's key pair:** create it on your gateway, or on your own system with the WireGuard tools.

```bash
wg genkey | tee gateway.key | wg pubkey > gateway.pub
```

* `gateway.key`: your gateway's private key. It never leaves the gateway.
* `gateway.pub`: your gateway's public key. Enter it in the portal.

To create the RADIUSaaS key pair yourself, run `wg genkey | tee radiusaas.key | wg pubkey > radiusaas.pub`. Then enter `radiusaas.key` in the portal and use `radiusaas.pub` on your gateway. On Windows, `wg.exe` from WireGuard for Windows provides the same `genkey` and `pubkey` commands.

If the connection runs on several instances, use one RADIUSaaS key pair per instance.

{% hint style="warning" %}
Use a separate key pair for every connection. The portal stores the RADIUSaaS private keys as secrets and never shows them again. The RADIUSaaS public key of each instance is shown in the connection details. If you created the RADIUSaaS keys yourself, delete the `.key` files once you've entered them in the portal.
{% endhint %}

## Choose how the tunnel is set up

| Connection setup                    | Requirements                                                                                                                                                                                                                                    |
| ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **The instance dials your gateway** | Your WireGuard gateway needs a public IPv4 address and UDP port. Nothing has to be opened towards the instance.                                                                                                                                  |
| **Your gateway dials the instance** | Your gateway initiates the tunnel to the instance on a listen port assigned to the connection. Configure a persistent keepalive on your side so the tunnel stays up while idle. Use this setup if your gateway has no public IPv4 address. |

The connection setup also decides which instance options are available.

## Create the connection in the portal

1. Open **Connectivity → Local Network Connections**, click **Add connection** and choose **WireGuard**.
2. **General**: enter a **Name**, for example `Headquarters`. The connection ID is generated from this name and can't be changed later.
3. **Tunnel**: these are the values for the main instance.
   * **Tunnel address on main**: the RADIUSaaS tunnel address as a `/30` or `/31`, for example `169.254.100.5/30`. It must be unique per connection.
   * **Connection setup**: **The instance dials your gateway** or **Your gateway dials the instance**.
   * **WireGuard private key on main**: click **Generate key pair**, or enter the content of `radiusaas.key`. After you generate the pair, the wizard shows the **Public key** to enter on your gateway.
   * **Listen port on main**: only for **Your gateway dials the instance**. Select one of the fixed UDP ports. It must be unique per connection. The text above the field shows the address to point your gateway at, for example `198.51.100.10:51820`.
   * **MTU**: keep the default of `1420` unless your uplink requires a smaller value.
4. **Routing**:
   * **Peer setup**: **Single peer**.
   * **Peer public key**: the content of `gateway.pub`.
   * **Peer endpoint**: your gateway's public IPv4 address and UDP port, for example `203.0.113.20:51820`. Required for **The instance dials your gateway**, because the instance dials this endpoint. Optional for **Your gateway dials the instance**: when set, the instance dials your gateway as well.
   * **Customer subnets**: the IPv4 networks of your RADIUS clients, comma-separated, for example `10.20.0.0/24`.
5. **Instances**: choose **One instance** and select the instance, or use several instances as described in [Use several instances](wireguard.md#use-several-instances).
6. Click **Add**.

<!-- TODO reviewer: confirm that the peer endpoint is required when the instance dials your gateway. The portal says "The instance dials this endpoint, so it must be reachable from the internet" but doesn't mark the field as required. -->

<figure><img src="../../../.gitbook/assets/lnc-wireguard-tunnel.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/lnc-wireguard-routing.png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
**Multiple sites** connects several sites on one interface, with one tunnel per site. For each site, enter its public key, its allowed IPs (the site's networks) and optionally its endpoint. A network must not appear under more than one peer.
{% endhint %}

## Use several instances

A connection can run on several instances. Your site then holds one tunnel per instance, and you choose who switches between them when one fails.

| Instance option                                            | Available with                      | Your RADIUS clients send to                                  |
| ---------------------------------------------------------- | ----------------------------------- | ------------------------------------------------------------ |
| **One instance**                                           | Both connection setups              | The instance's tunnel address                                |
| **Several instances, RADIUS clients fail over themselves** | Both connection setups              | Every instance's tunnel address, as primary, secondary, etc. |
| **Several instances, one service address**                 | **Your gateway dials the instance** | One service address                                          |

**Several instances, one service address** isn't available when the instances dial your gateway: every instance dials the same endpoint of your gateway, so there's only one interface there to carry the service address.

### Instances and their material

Tick every instance the connection should run on. The main instance uses the tunnel address and key material from the **Tunnel** step. For every other instance, fill in:

* **Tunnel address on …** (required): this instance's own `/30` or `/31`, for example `169.254.100.9/30`. It must be distinct from the tunnel networks on the other instances, because all tunnels are up at the same time.
* **WireGuard private key on …**: click **Generate key pair**, or enter this instance's own RADIUSaaS private key.
  * Required when the instances dial your gateway. With the same key on several instances, your gateway would see one peer whose endpoint flips between them on every handshake.
  * Recommended when your gateway dials the instances. With the same key on several instances, your gateway can only hold one of their tunnels at a time.
* **Listen port on …** (optional, only for **Your gateway dials the instance**): by default the same port as on main.
* **Peer public key towards …** (optional): only needed if your gateway uses a separate WireGuard key for its tunnel to this instance.

### Several instances, RADIUS clients fail over themselves

Each instance has its own tunnel address. Below the instance list, the wizard shows the **RADIUS server addresses for your clients**. Enter them on each RADIUS client as its server list, in the order the site should prefer. The connection details list them again. Failover uses the RADIUS clients' own timeouts, and your gateway only needs one plain route per tunnel.

<figure><img src="../../../.gitbook/assets/lnc-wireguard-failover.png" alt=""><figcaption></figcaption></figure>

### Several instances, one service address

Every selected instance carries the same extra address. Your RADIUS clients know only this one server, and your gateway decides by route metric which tunnel carries it.

* **Service address** (required): one IPv4 host address, for example `169.254.200.1`. RADIUSaaS installs it as `/32` on every instance, next to the instance's tunnel address. It must lie outside the tunnel networks and your customer subnets.

Give the tunnel to the instance nearest to your site the best route metric, for example `10` for the nearest instance, then `20` and `30` for the others.

{% hint style="warning" %}
Your gateway needs one WireGuard interface per instance, because the same `/32` can't be in the allowed IPs of several peers on one interface. WireGuard has no liveness signal, so your gateway also needs active gateway monitoring to withdraw the route of a dead tunnel. Most consumer routers can't do this. In that case, use **Several instances, RADIUS clients fail over themselves**.
{% endhint %}

<figure><img src="../../../.gitbook/assets/lnc-wireguard-service-address.png" alt=""><figcaption></figcaption></figure>

## Configure your gateway

Set up a WireGuard interface with your gateway's private key and tunnel address, and a peer with the RADIUSaaS public key. Take the public key from the connection details (**WireGuard public key**), or use `radiusaas.pub` if you created the key pair yourself. Use the tab that matches your connection setup.

{% tabs %}
{% tab title="The instance dials your gateway" %}
```ini
[Interface]
PrivateKey = <content of gateway.key>
Address = 169.254.100.6/30
ListenPort = 51820
MTU = 1420

[Peer]
PublicKey = <RADIUSaaS public key>
AllowedIPs = 169.254.100.5/32
```

Your gateway listens on UDP `51820`. The RADIUSaaS peer needs no endpoint, because the instance dials your gateway.
{% endtab %}

{% tab title="Your gateway dials the instance" %}
```ini
[Interface]
PrivateKey = <content of gateway.key>
Address = 169.254.100.6/30
MTU = 1420

[Peer]
PublicKey = <RADIUSaaS public key>
AllowedIPs = 169.254.100.5/32
Endpoint = <listen port address from the connection details>
PersistentKeepalive = 25
```

Take the endpoint from the connection details in the portal: **Instances → Listen port**, for example `198.51.100.10:51820`.
{% endtab %}
{% endtabs %}

Your gateway also needs to:

* Route only the RADIUSaaS addresses (tunnel addresses, and the service address if used) through WireGuard.
* Forward RADIUS traffic from your RADIUS clients to these addresses on UDP `1812` and `1813`.
* Not apply NAT to this traffic.

If the gateway isn't the default gateway of your RADIUS clients, add a route for the RADIUSaaS addresses via the gateway's LAN address on their default gateway.

### Several instances, RADIUS clients fail over themselves

One interface with one peer per instance is enough, because every instance has its own tunnel address. Give the interface your gateway's tunnel address towards each instance:

```ini
[Interface]
PrivateKey = <content of gateway.key>
Address = 169.254.100.6/30, 169.254.100.10/30
MTU = 1420

[Peer]
# main
PublicKey = <RADIUSaaS public key of main>
AllowedIPs = 169.254.100.5/32
Endpoint = <listen port address of main>
PersistentKeepalive = 25

[Peer]
# secondary
PublicKey = <RADIUSaaS public key of secondary>
AllowedIPs = 169.254.100.9/32
Endpoint = <listen port address of secondary>
PersistentKeepalive = 25
```

This example is for **Your gateway dials the instance**. For **The instance dials your gateway**, add `ListenPort = 51820` to `[Interface]` and remove `Endpoint` and `PersistentKeepalive` from the peers.

### Several instances, one service address

Create one WireGuard interface per instance. Each peer's allowed IPs contain the instance's tunnel address and the service address. Disable the automatic routes, and add the route to the service address with the metric of that instance. Example for a Linux gateway with `wg-quick`:

{% tabs %}
{% tab title="wg-main.conf" %}
```ini
[Interface]
PrivateKey = <content of gateway.key>
Address = 169.254.100.6/30
MTU = 1420
Table = off
PostUp = ip route add 169.254.200.1/32 dev %i metric 10

[Peer]
PublicKey = <RADIUSaaS public key of main>
AllowedIPs = 169.254.100.5/32, 169.254.200.1/32
Endpoint = <listen port address of main>
PersistentKeepalive = 25
```
{% endtab %}

{% tab title="wg-secondary.conf" %}
```ini
[Interface]
PrivateKey = <content of gateway.key>
Address = 169.254.100.10/30
MTU = 1420
Table = off
PostUp = ip route add 169.254.200.1/32 dev %i metric 20

[Peer]
PublicKey = <RADIUSaaS public key of secondary>
AllowedIPs = 169.254.100.9/32, 169.254.200.1/32
Endpoint = <listen port address of secondary>
PersistentKeepalive = 25
```
{% endtab %}
{% endtabs %}

The interface of a dead tunnel stays up, and so does its route. Your gateway monitoring has to detect the dead tunnel, for example by checking the latest handshake or pinging the instance's tunnel address, and remove that route.

## Enable and test

1. Under [RADIUS connectivity](./#radius-connectivity), tick the connection and click **Save**. The instance only answers on the listen port once the connection is enabled.
2. On your RADIUS clients, add RADIUSaaS as RADIUS server with UDP port `1812` (and `1813` for accounting), connection mode **RADIUS** (not RadSec), and the shared secret from **Connectivity → Server Settings**, section **RADIUS / UDP**. As server address, use:
   * **One instance:** the RADIUSaaS tunnel address, for example `169.254.100.5`.
   * **RADIUS clients fail over themselves:** every instance's tunnel address in your preferred order, for example `169.254.100.5`, then `169.254.100.9`.
   * **One service address:** the service address, for example `169.254.200.1`.
3. On your gateway, check that the WireGuard handshake succeeds for every tunnel, for example with `wg show` (**latest handshake**). Under RADIUS connectivity, the connection's status shouldn't show **Down**.
4. Authenticate a client, then check the [Logs](../../insights/log.md) in the admin portal. The request shows the RADIUS client's local address as **Client-IP-Address**, for example `10.20.0.15`.

<!-- TODO reviewer: confirm the field name Client-IP-Address in the Logs for a request that arrives through a tunnel. -->

{% hint style="info" %}
**No handshake:** check that the keys aren't swapped, that the endpoint and port are correct, and that the connection is selected under RADIUS connectivity.

**Handshake, but no RADIUS reply:** check that the RADIUS client's network is in **Customer subnets**, that the RADIUS client's traffic for the RADIUSaaS address reaches the gateway, that no NAT is applied, and that the shared secret matches the one under **Server Settings → RADIUS / UDP**.
{% endhint %}
