# Security

## IPsec

- datagram level encryption (for BGP, DNS as well)
- can be used to implement VPN

## Virtual Private Network (VPN)

### Motivation

- company with multiple locations wants everything to appear as one big network
- workers want to access restricted content outside company
- students wnat to access library outside university
- bypass regional blocks (Netflix)

### Realization

- pretend you are somewhere else
- virtual network interfaces on both ends
- encapsulation
    - virtual ends establish an association using software (**tunneling**)
- can provide privacy

## Other protocols

### DNSSEC

- DNS needs integrity and authenticity, not confidentiality
- use key exchange, sign RRs

### BGPSec

- integrity and authenticity
- no confidentiality needed either

### Email - PGP

- confidentiality, integrity, authentication
- each user has a private-public key pair
- each email uses a symmetric key

## Firewall

- allow some datagrams to pass, and block others
- stateless
- prevent illegal access, and DoS attacks

### Stateless packet filtering

- block packet protocol types
- based on destination and source IP address, port numbers
- ICMP (`ping`)
- block inbound TCP ACK bit 0 (trying to initiate TCP connection, but no server inside network)

### Stateful packet filtering

- track status of every TCP connection
    - if something looks strange, block it
    - track timeouts
- track UDP status

### Application gateways

- filter based on application data
    - a user enters wrong passwords too many times, block the user
    - DNS server and URL patterns

### Intrusion detection system

- packet filtering only looks at headers
- IDS looks at contents
