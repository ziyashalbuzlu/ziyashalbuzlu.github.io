# Ziya Shalbuzlu's Website

Personal website and cybersecurity portfolio built with Astro and AstroPaper.

## SOC Home Lab Project

The first project documents a practical Windows monitoring environment built with Linux Mint, KVM, Wazuh, and Sysmon.

The project article is available at [Building a SOC Home Lab: Wazuh, Sysmon and Custom PowerShell Detection](src/content/posts/building-a-soc-home-lab-with-kvm-on-linux-mint.md).

### Architecture

```text
Linux Mint host
├── KVM/QEMU NAT network: 192.168.122.0/24
├── Wazuh Server (Ubuntu Server 26.04.1)
│   ├── Wazuh Manager
│   ├── Wazuh Indexer
│   ├── Wazuh Dashboard
│   └── Address: 192.168.122.99
├── Windows 10 endpoint
│   ├── Wazuh Agent 5.0.0
│   ├── Sysmon Operational event channel
│   ├── Agent name: Windows-10-Lab
│   └── Address: 192.168.122.190
└── Kali Linux testing environment
```

### Technologies

- Linux Mint
- KVM/QEMU and virt-manager
- Ubuntu Server
- Wazuh 5.0.0
- Wazuh Agent 5.0.0
- Microsoft Sysmon
- Windows 10
- JSON event normalization
- Custom Wazuh decoders and rules
- MITRE ATT&CK

### Lab Components

- Wazuh Dashboard, Indexer, and Manager
- Windows 10 process telemetry
- Sysmon Event ID 1 process creation events
- A custom `powershell-encodedcommand` integration
- A custom root decoder and PowerShell child decoder
- A Medium severity custom detection rule
- A one-minute custom detector
- Benign PowerShell EncodedCommand test events

### Detection Workflow

```text
Windows process
  -> Sysmon Event ID 1
  -> Wazuh Agent event-channel collection
  -> Wazuh JSON event
  -> Root decoder parsing
  -> Child decoder normalization
  -> Custom detection rule
  -> Active custom detector
  -> Threat Hunting finding
```

The custom rule matches:

```yaml
detection:
  selection:
    process.name: powershell.exe
    process.command_line|contains: "-EncodedCommand"
  condition: selection
```

### MITRE ATT&CK Mapping

- Tactic: Execution — `TA0002`
- Technique: Command and Scripting Interpreter — `T1059`
- Sub-technique: PowerShell — `T1059.001`

### Evidence Screenshots

Screenshots are stored in [src/assets/images/post_1](src/assets/images/post_1). The article includes evidence for:

- Windows Agent deployment and endpoint visibility
- Sysmon installation and event collection
- Benign Notepad and PowerShell process events
- PowerShell Base64 decoding
- Custom integration, decoder, and rule configuration
- Log Test and rule promotion
- Custom detector configuration
- Threat Hunting detection results and final finding details

### Key Results

- Wazuh Agent 5.0.0 was connected to the Windows 10 endpoint.
- Sysmon process events were collected and visible in Wazuh Discover.
- A benign Notepad event established the process collection baseline.
- A benign PowerShell EncodedCommand event was collected and investigated.
- A custom root/child decoder chain normalized the JSON event.
- The custom rule evaluated successfully: `1 rule evaluated`, `1 matched`.
- The active detector generated one Medium-level finding for the benign validation event.

### Limitations

- The validation demonstrates behavior detection, not a real cyberattack.
- The lab includes one Windows endpoint and one controlled detection scenario.
- Encoded PowerShell can be legitimate and requires contextual analyst review.
- The environment does not cover every Sysmon event source, authentication telemetry, network monitoring, or full incident-response workflow.
- The Wazuh 5.1.0 installation assets returned HTTP 403 in this environment; Wazuh 5.0.0 was deployed successfully.

## Local Development

Requirements:

- Node.js 22.23.4 or newer
- pnpm

```bash
pnpm install
pnpm dev
```

Production validation:

```bash
pnpm build
```
