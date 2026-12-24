# Snort IDS lab • Reading packet alerts

An Ubuntu sensor monitors traffic on a VirtualBox host-only network shared with a Kali lab VM. The exercise compares three custom Snort signatures with the packets that trigger them.

```mermaid
flowchart TD
    A[Lab client] --> B[Host-only network]
    B --> C[Ubuntu sensor interface]
    C --> D[Snort local rules]
    D --> E[Console alerts]
```

## What the rules establish

The [rule file](configs/local.rules) is the source of truth. The message attached to a rule can be more specific than its actual match.

| SID | Packet condition | Interpretation |
| --- | --- | --- |
| 1000001 | ICMP to HOME_NET | Includes ICMP types beyond echo requests. |
| 1000002 | TCP with SYN flag pattern to HOME_NET | A routine connection can match. A single hit cannot establish a scan. |
| 1000003 | TCP to destination port 80 in HOME_NET | Does not validate HTTP content. A SYN to port 80 can satisfy both TCP signatures. |

## Reproduce the observation

1. Attach both VMs to the same host-only network. Use `ip -br addr` on Ubuntu to identify the lab interface.
2. Use a Snort 2 installation with its support files. Compare [snort.conf](configs/snort.conf) with the installed configuration. Match `HOME_NET` to the lab subnet and ensure the active rule path includes the supplied local rules. Back up any existing rules first.
3. Validate the configuration before listening. The example assumes the installed path below and interface `enp0s8`. Substitute your own values.

```sh
sudo snort -T -c /etc/snort/snort.conf -i enp0s8
sudo snort -A console -q -c /etc/snort/snort.conf -i enp0s8
```

4. From the other VM, ping the sensor once and open a page on an existing lab HTTP server on the sensor's port 80. Record the time, source, destination and SID for each match.
5. Compare the alerts with the actions you performed. Record repeated matches separately from unique connections.

## Troubleshooting

If validation fails, inspect the first missing include or unsupported directive. Snort 3 uses a different configuration format. If validation passes but no alerts appear, verify the capture interface, rule include and destination subnet. A sensor on a virtual switch may see only traffic addressed to it.
