# DNS (Domain Name System) Basics

## Introduction

The Domain Name System (DNS) is a hierarchical, distributed naming system for computers, services, and other resources connected to the Internet or a private network. DNS translates human-readable domain names (like `example.com`) into IP addresses (like `93.184.216.34`) that computers use to identify each other on the network.

## How DNS Works

When you type a domain name into your browser, your computer queries DNS servers to resolve the name to an IP address:

1. **Query**: Your computer asks a DNS resolver (usually provided by your ISP) for the IP address
2. **Recursive Resolution**: The resolver queries root DNS servers, then top-level domain (TLD) servers, then authoritative name servers
3. **Response**: The authoritative name server returns the IP address
4. **Caching**: The resolver caches the result for future queries

## DNS Record Types

DNS records are stored in zone files and define how domains and subdomains are handled. Each record type serves a specific purpose.

### A Record (Address Record)
- **Purpose**: Maps a domain name to an IPv4 address
- **Example**: `example.com. IN A 93.184.216.34`
- **Use Case**: Primary record type for IPv4 address resolution

### AAAA Record (IPv6 Address Record)
- **Purpose**: Maps a domain name to an IPv6 address
- **Example**: `example.com. IN AAAA 2606:2800:220:1:248:1893:25c8:1946`
- **Use Case**: Required for IPv6 connectivity; provides the IPv6 equivalent of an A record

### NS Record (Name Server Record)
- **Purpose**: Delegates a DNS zone to authoritative name servers
- **Example**: `example.com. IN NS ns1.example.com.`
- **Use Case**: 
  - Specifies which name servers are authoritative for a domain
  - Used for DNS zone delegation
  - Required for proper DNS resolution hierarchy

### CNAME Record (Canonical Name Record)
- **Purpose**: Creates an alias from one domain name to another
- **Example**: `www.example.com. IN CNAME example.com.`
- **Use Case**: Points one domain name to another domain name (not an IP address)
- **Note**: Cannot coexist with other record types for the same name

### MX Record (Mail Exchange Record)
- **Purpose**: Specifies mail servers responsible for accepting email for a domain
- **Example**: `example.com. IN MX 10 mail.example.com.`
- **Use Case**: Email routing; includes a priority number (lower = higher priority)

### TXT Record (Text Record)
- **Purpose**: Stores arbitrary text data
- **Example**: `example.com. IN TXT "v=spf1 mx ~all"`
- **Use Case**: 
  - SPF (Sender Policy Framework) records for email
  - DKIM (DomainKeys Identified Mail) records
  - Domain verification
  - General text information

### SOA Record (Start of Authority Record)
- **Purpose**: Contains administrative information about a DNS zone
- **Example**: 
  ```
  example.com. IN SOA ns1.example.com. admin.example.com. (
      2024010101  ; Serial number
      3600        ; Refresh interval
      1800        ; Retry interval
      604800      ; Expire interval
      86400       ; Minimum TTL
  )
  ```
- **Use Case**: Defines the authoritative name server and zone parameters
- **Components**:
  - Primary name server
  - Responsible party email
  - Serial number (incremented on zone updates)
  - Refresh, retry, expire, and minimum TTL values

### PTR Record (Pointer Record)
- **Purpose**: Maps an IP address to a domain name (reverse DNS)
- **Example**: `34.216.184.93.in-addr.arpa. IN PTR example.com.`
- **Use Case**: Reverse DNS lookups (IP to domain name)

### SRV Record (Service Record)
- **Purpose**: Specifies the location of services
- **Example**: `_http._tcp.example.com. IN SRV 10 5 80 www.example.com.`
- **Use Case**: Defines services available on a domain (format: priority weight port target)

### DNSKEY Record (DNS Key Record)
- **Purpose**: Stores the public key used in DNSSEC (DNS Security Extensions)
- **Example**: `example.com. IN DNSKEY 257 3 13 ...`
- **Use Case**: 
  - Part of DNSSEC implementation
  - Contains the public signing key for a DNS zone
  - Used to verify DNS record authenticity
- **Flags**:
  - **Zone Key Signing Key (ZSK)**: Used to sign DNSKEY records
  - **Key Signing Key (KSK)**: Used to sign the DNSKEY record set

### RRSIG Record (Resource Record Signature)
- **Purpose**: Contains the digital signature for a DNS record set
- **Example**: `example.com. IN RRSIG A 13 2 3600 ...`
- **Use Case**: DNSSEC signature verification

### DS Record (Delegation Signer Record)
- **Purpose**: Links a parent zone to a child zone's DNSKEY
- **Example**: `example.com. IN DS 12345 13 2 ...`
- **Use Case**: DNSSEC chain of trust between parent and child zones

### NSEC/NSEC3 Records (Next Secure Record)
- **Purpose**: Provides authenticated denial of existence for DNSSEC
- **Use Case**: Proves that a requested record doesn't exist

## DNS Zone Delegation

DNS zone delegation is the process of assigning responsibility for a subdomain to different name servers. This is done using NS records.

### How Delegation Works

1. **Parent Zone**: Contains NS records pointing to child zone name servers
2. **Child Zone**: Has its own authoritative name servers and zone file
3. **Glue Records**: A records in the parent zone that provide IP addresses for child zone name servers (prevents circular dependencies)

### Example
```
; Parent zone (com.)
example.com.    IN NS    ns1.example.com.
example.com.    IN NS    ns2.example.com.
ns1.example.com. IN A    192.0.2.1
ns2.example.com. IN A    192.0.2.2

; Child zone (example.com.)
; Managed by ns1.example.com and ns2.example.com
www.example.com. IN A    93.184.216.34
```

## DNSSEC (DNS Security Extensions)

DNSSEC adds cryptographic authentication to DNS responses to prevent DNS spoofing and cache poisoning attacks.

### Key Components

1. **DNSKEY**: Public keys used to sign DNS records
2. **RRSIG**: Digital signatures for record sets
3. **DS**: Delegation Signer records linking parent and child zones
4. **NSEC/NSEC3**: Authenticated denial of existence

### DNSSEC Chain of Trust

- Root zone signs TLD zones
- TLD zones sign second-level domains
- Each zone signs its own records
- Validators verify signatures using public keys (DNSKEY records)

## DNS Query Process

### Recursive Query Flow

1. **Client** → **Recursive Resolver**: "What is the IP for example.com?"
2. **Recursive Resolver** → **Root Server**: "What is the IP for example.com?"
3. **Root Server** → **Recursive Resolver**: "Ask .com TLD servers (list of .com NS records)"
4. **Recursive Resolver** → **.com TLD Server**: "What is the IP for example.com?"
5. **.com TLD Server** → **Recursive Resolver**: "Ask example.com name servers (list of NS records)"
6. **Recursive Resolver** → **example.com Name Server**: "What is the IP for example.com?"
7. **example.com Name Server** → **Recursive Resolver**: "93.184.216.34"
8. **Recursive Resolver** → **Client**: "93.184.216.34"

## Common DNS Tools

### Command-Line Tools

- **dig** (Domain Information Groper): Most powerful DNS query tool
  - `dig example.com` - Basic query
  - `dig example.com AAAA` - Query specific record type
  - `dig example.com +short` - Short output
  - `dig example.com MX` - Query MX records
  - `dig @8.8.8.8 example.com` - Query specific DNS server

#### Common dig Options

**`+short`** - Returns only the answer data (just the IP address or record value):
```bash
dig example.com +short
# Output: 93.184.216.34
```

**`+noall +answer`** - Shows only the answer section (cleaner than default output):
```bash
dig example.com +noall +answer
# Output: example.com.    3600    IN    A    93.184.216.34
```

**`@server`** - Query a specific DNS server:
```bash
dig @8.8.8.8 example.com
dig @1.1.1.1 example.com
```

**`-x`** - Reverse DNS lookup (IP to domain):
```bash
dig -x 93.184.216.34
```

**`+trace`** - Trace the DNS resolution path from root servers:
```bash
dig example.com +trace
```

**`+noedns`** - Disable EDNS (Extension Mechanisms for DNS):
```bash
dig example.com +noedns
```

- **nslookup**: Interactive DNS query tool
  - `nslookup example.com`
  - `nslookup -type=MX example.com`

- **host**: Simple DNS lookup utility
  - `host example.com`
  - `host -t MX example.com`

- **whois**: Query domain registration information
  - `whois example.com`

### DNS Record Format

Standard DNS record format:
```
NAME    TTL    CLASS    TYPE    RDATA
```

- **NAME**: Domain name
- **TTL**: Time to live (seconds)
- **CLASS**: Usually "IN" (Internet)
- **TYPE**: Record type (A, AAAA, NS, MX, etc.)
- **RDATA**: Record-specific data

## Important Concepts

### TTL (Time to Live)
- Specifies how long a DNS record can be cached
- Lower TTL = more frequent updates, more queries
- Higher TTL = less frequent updates, fewer queries

### Authoritative vs. Non-Authoritative
- **Authoritative**: Response comes directly from the zone's name server
- **Non-Authoritative**: Response comes from a cached copy

### Root Hints
- List of root DNS servers
- Used to bootstrap DNS resolution
- Currently 13 root server clusters (A through M)

### DNS Caching
- Resolvers cache responses to reduce query load
- Respects TTL values
- Improves response time for repeated queries

## Practical Examples

### Querying Different Record Types

```bash
# A record (IPv4)
dig example.com A

# AAAA record (IPv6)
dig example.com AAAA

# Name servers
dig example.com NS

# Mail exchange
dig example.com MX

# DNSSEC public key
dig example.com DNSKEY

# Text records
dig example.com TXT

# Canonical name
dig www.example.com CNAME
```

### Reverse DNS Lookup

```bash
# IPv4 reverse lookup
dig -x 93.184.216.34

# IPv6 reverse lookup
dig -x 2606:2800:220:1:248:1893:25c8:1946
```

### Zone Transfer (AXFR)

```bash
# Attempt zone transfer (usually restricted)
dig @ns1.example.com example.com AXFR
```

## Security Considerations

1. **DNS Spoofing**: Attackers can provide false DNS responses
2. **Cache Poisoning**: Corrupting DNS cache with false data
3. **DNS Amplification**: Using DNS servers in DDoS attacks
4. **DNSSEC**: Mitigates many DNS security issues through cryptographic verification

## Summary

Understanding DNS is crucial for network administration, cybersecurity, and troubleshooting. Key takeaways:

- DNS translates domain names to IP addresses
- Different record types serve different purposes (A for IPv4, AAAA for IPv6, NS for delegation, DNSKEY for DNSSEC)
- Zone delegation uses NS records to assign responsibility for subdomains
- DNSSEC provides cryptographic authentication for DNS responses
- Tools like `dig`, `nslookup`, and `host` are essential for DNS troubleshooting
