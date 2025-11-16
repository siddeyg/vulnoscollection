# Vulnerable OS Collection - Architecture Guide

## System Architecture Overview

The Vulnerable OS Collection employs a modular, isolated architecture where each vulnerability category is encapsulated within its own virtual machine. This design pattern ensures clean separation of concerns and optimal learning experiences.

## Architectural Patterns

### 1. Monolithic Isolation Pattern

Each VM operates as an independent, self-contained unit:

```
┌─────────────────────────────────────────────────────────┐
│  Host Machine                                           │
│  ┌───────────────┐  ┌───────────────┐                  │
│  │ VirtualBox/   │  │  Network      │                  │
│  │ VMware        │◄─┤  Configuration│                  │
│  └───────┬───────┘  └───────────────┘                  │
│          │                                              │
│  ┌───────┼────────────────────────────────────────┐   │
│  │       ▼                                        │   │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐       │   │
│  │  │ CI OS   │  │ AFU OS  │  │ XSS OS  │ ...   │   │
│  │  └─────────┘  └─────────┘  └─────────┘       │   │
│  │   10 apps      16 apps      15 apps          │   │
│  └───────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘
```

**Benefits:**
- Clean environment reset per category
- No cross-contamination between exercises
- Parallel learning possible
- Resource isolation

### 2. Application Layer Architecture

Within each VM:

```
┌─────────────────────────────────────────────┐
│  Vulnerable OS (Ubuntu Linux)               │
│                                             │
│  ┌────────────────────────────────────┐    │
│  │  Web Server Layer                  │    │
│  │  ┌──────────┐  ┌──────────┐       │    │
│  │  │ Apache   │  │  Nginx   │       │    │
│  │  └────┬─────┘  └────┬─────┘       │    │
│  └───────┼─────────────┼──────────────┘    │
│          │             │                   │
│  ┌───────┼─────────────┼──────────────┐    │
│  │       ▼             ▼              │    │
│  │  Application Layer                 │    │
│  │  ┌────────┐ ┌────────┐ ┌────────┐ │    │
│  │  │ App 1  │ │ App 2  │ │ App N  │ │    │
│  │  │ (PHP)  │ │ (PHP)  │ │ (PHP)  │ │    │
│  │  └───┬────┘ └───┬────┘ └───┬────┘ │    │
│  └──────┼──────────┼──────────┼───────┘    │
│         │          │          │            │
│  ┌──────┼──────────┼──────────┼───────┐    │
│  │      ▼          ▼          ▼       │    │
│  │  Database Layer                    │    │
│  │  ┌──────────┐  ┌──────────┐       │    │
│  │  │  MySQL   │  │PostgreSQL│       │    │
│  │  └──────────┘  └──────────┘       │    │
│  └────────────────────────────────────┘    │
└─────────────────────────────────────────────┘
```

## Network Architecture

### Recommended: Host-Only Network

```
┌────────────────────────────────────────┐
│  Host Machine (192.168.56.1)          │
│                                        │
│  ┌──────────────────────────────┐     │
│  │  Virtual Network Adapter     │     │
│  │  (vboxnet0 / vmnet1)         │     │
│  └───────────┬──────────────────┘     │
│              │                         │
│  ┌───────────┼──────────────────────┐ │
│  │           ▼                      │ │
│  │  ┌─────────────────┐            │ │
│  │  │ Vulnerable OS 1 │            │ │
│  │  │ 192.168.56.101  │            │ │
│  │  └─────────────────┘            │ │
│  │  ┌─────────────────┐            │ │
│  │  │ Vulnerable OS 2 │            │ │
│  │  │ 192.168.56.102  │            │ │
│  │  └─────────────────┘            │ │
│  │         ...                     │ │
│  └─────────────────────────────────┘ │
│                                       │
│  ✗ No Internet Access                │
└────────────────────────────────────────┘
```

**Security Features:**
- Complete isolation from internet
- Host-only communication
- Firewall protection
- No external exposure

## Component Breakdown

### Virtual Machine Layer

**Base OS:** Ubuntu Linux
- Stable, well-documented
- Large community support
- Familiar to security professionals
- Easy package management

**Virtualization Format:** OVF
- Cross-platform compatibility
- Standardized configuration
- Easy distribution

### Web Application Layer

**Technology Diversity:**

| Technology | Count | Percentage |
|------------|-------|------------|
| PHP Apps   | 45+   | 83%        |
| CMS        | 20+   | 37%        |
| Custom     | 15+   | 28%        |
| Legacy     | 30+   | 55%        |

### Database Layer

**Supported Systems:**
- MySQL (primary)
- PostgreSQL (secondary)
- SQLite (minimal deployments)

## Data Flow Architecture

### User Access Flow

```
┌────────────┐
│   User     │
│  Browser   │
└─────┬──────┘
      │ HTTP Request
      ▼
┌────────────┐
│ Host-Only  │
│  Network   │
└─────┬──────┘
      │
      ▼
┌────────────┐
│   Apache   │
│  /Nginx    │
└─────┬──────┘
      │
      ▼
┌────────────┐
│Vulnerable  │
│   App      │
└─────┬──────┘
      │
      ▼
┌────────────┐
│  Database  │
└────────────┘
```

### Exploitation Flow

```
┌────────────┐
│  Attacker  │
│   (User)   │
└─────┬──────┘
      │ Malicious Input
      ▼
┌────────────┐
│    Web     │
│   Server   │
└─────┬──────┘
      │ No Validation
      ▼
┌────────────┐
│Vulnerable  │
│ Component  │
└─────┬──────┘
      │
      ▼
┌────────────┐
│  Exploit   │
│ Execution  │
└────────────┘
```

## Security Architecture

### Intended Security Model

```
┌─────────────────────────────────────┐
│  ISOLATED LAB ENVIRONMENT           │
│  ┌───────────────────────────────┐  │
│  │  Firewall Protection          │  │
│  │  ┌─────────────────────────┐  │  │
│  │  │ Host-Only Network       │  │  │
│  │  │ ┌─────────────────────┐ │  │  │
│  │  │ │ Vulnerable VMs      │ │  │  │
│  │  │ │ (NO INTERNET)       │ │  │  │
│  │  │ └─────────────────────┘ │  │  │
│  │  └─────────────────────────┘  │  │
│  └───────────────────────────────┘  │
└─────────────────────────────────────┘
```

## Scalability Considerations

### Resource Requirements per VM

```
┌──────────────┬──────┬──────┬───────┐
│     VM       │ RAM  │ CPU  │ Disk  │
├──────────────┼──────┼──────┼───────┤
│ CI OS        │ 1GB  │ 1vCPU│ 8GB   │
│ AFU OS       │ 2GB  │ 1vCPU│ 10GB  │
│ XSS OS       │ 1GB  │ 1vCPU│ 8GB   │
│ SQLi OS      │ 1GB  │ 1vCPU│ 8GB   │
└──────────────┴──────┴──────┴───────┘
Total: 5GB RAM, 4vCPU, 34GB Disk
```

## Documentation Architecture

### Documentation-First Design

```
Repository Structure
├── README.rst (Entry Point)
├── Manuals/ (99 pages, 12.6 MB)
│   ├── Detailed guides
│   └── Screenshots
├── claude.md (Analysis)
└── docs/ (Organized documentation)
    ├── index.md
    ├── command-reference.md
    ├── architecture.md (this file)
    └── ...
```

**Documentation Metrics:**
- 97% of repository is documentation
- Comprehensive coverage
- Multiple languages (English, German)
- Multiple formats (RST, MD, PDF)

---

**Version:** 1.0
**Last Updated:** November 16, 2025
