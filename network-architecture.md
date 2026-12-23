# The Frankie Shop — Marais
## Logical Wi-Fi and POS network overview

This diagram presents a high-level, portfolio-safe view of the deployed connectivity. It documents the known service relationships without publishing wireless names, passwords, IP addresses, device identifiers, or detailed security settings.

```mermaid
flowchart TB
    Internet["Existing fibre internet connection"]
    Network["Boutique network infrastructure<br/>Configuration details intentionally omitted"]
    Controller["UniFi virtual controller<br/>Centralised access point management"]
    AP1["UniFi access point"]
    AP2["UniFi access point"]
    Guest["Guest Wi-Fi"]
    Staff["Staff Wi-Fi"]
    Stock["Stock operations Wi-Fi"]
    POS["Shopify POS iPad"]
    Till["Cash register"]
    Payment["Card payment terminal (TPE)"]

    Internet --> Network
    Network <-->|Management| Controller
    Network --> AP1
    Network --> AP2
    AP1 --- Guest
    AP1 --- Staff
    AP2 --- Stock
    Staff --> POS
    POS --> Till
    POS --> Payment
```

## Components and responsibilities

| Component | Role |
| --- | --- |
| Existing fibre connection | Provides the boutique's internet service. |
| UniFi access points | Provide wireless connectivity in the boutique. |
| UniFi virtual controller | Centralises access point adoption and management. |
| Guest Wi-Fi | Separate wireless access for visitors. |
| Staff Wi-Fi | Wireless connectivity for daily staff operations and the POS connectivity check. |
| Stock operations Wi-Fi | Separate wireless access for stock-related operations. |
| Shopify POS package | iPad running Shopify POS, cash register and card payment terminal. |

## Scope and documentation notes

- Three distinct wireless networks were configured for guest, staff and stock operations.
- Access points were adopted into the UniFi virtual controller for centralised management.
- Shopify POS connectivity was tested on the deployed boutique Wi-Fi.
- The diagram is a logical overview, not a physical cabling plan or a detailed security design.
- Wireless network names, passwords, IP addressing, device identifiers and sensitive configuration details are intentionally excluded.
- The diagram does not imply that the three wireless networks use a particular VLAN, subnet, firewall policy or physical switch topology; those implementation details are not documented here.

**Author:** Mostafa GUELLIL
