---
title: "Building a SOC Home Lab with KVM on Linux Mint"
description: "Learn how to build a practical cybersecurity SOC home lab on Linux Mint using KVM, with virtualized monitoring, analysis, and defensive security workflows."
pubDatetime: 2026-12-25T15:17:15.079Z
tags:
  - cybersecurity
  - blue-team
  - soc
  - home-lab
  - kvm
  - linux
draft: false
---

# Building a SOC Home Lab: Wazuh, Sysmon and Custom PowerShell Detection

This project documents a practical Security Operations Center (SOC) home lab built on Linux Mint. The lab combines KVM virtualization, Wazuh 5.0.0, Windows endpoint telemetry, Sysmon process events, custom decoders, a Sigma-style detection rule, and an active Wazuh detector.

The result is not a claim that the lab detected a real cyberattack. The main validation is a benign PowerShell `EncodedCommand` simulation that generated a Medium-level finding and demonstrated the complete detection workflow: collection, normalization, matching, scheduling, and analyst investigation.

## Project Objectives

The project had the following goals:

- Build an isolated virtual SOC monitoring environment.
- Deploy Wazuh as the central SIEM and log manager.
- Connect a Windows 10 endpoint to Wazuh.
- Collect Windows process telemetry through Sysmon.
- Monitor PowerShell process creation events.
- Create a custom Wazuh integration.
- Develop custom root and child decoders.
- Normalize JSON security events into a consistent field structure.
- Create, test, and activate a custom detection rule.
- Generate and investigate a real finding from a controlled simulation.
- Map the behavior to MITRE ATT&CK.

## Lab Architecture

The host is a Linux Mint workstation running KVM/QEMU through `virt-manager`. It has 16 GB of physical RAM and uses the default KVM NAT network, `192.168.122.0/24`, with the gateway at `192.168.122.1`.

| Component        | Operating system      | Resources                          | Address                 |
| ---------------- | --------------------- | ---------------------------------- | ----------------------- |
| Wazuh Server     | Ubuntu Server 26.04.1 | 8192 MiB RAM, 4 vCPUs, 100 GB disk | 192.168.122.99          |
| Windows Endpoint | Windows 10 Pro        | 4096 MiB RAM                       | 192.168.122.190         |
| Kali Linux       | Kali Linux            | 2048 MiB RAM                       | Lab testing environment |

The Windows endpoint sends Sysmon process events to Wazuh through the Wazuh Agent. The Wazuh server centralizes the events for indexing, search, custom decoding, rule evaluation, and threat hunting.

![Wazuh endpoint overview](../../assets/images/post_1/wazuh-dashboard-endpoint-overview.png)

_The Wazuh Dashboard endpoint overview confirms that the Windows endpoint is visible to the manager._

## Virtualization and Network Configuration

The virtual machines are managed with `virt-manager` on top of KVM/QEMU. The lab uses KVM's NAT network so the guest systems can communicate with one another while remaining isolated from the physical LAN through a private virtual network.

The known addresses are:

- Wazuh server: `192.168.122.99`
- Windows endpoint: `192.168.122.190`
- KVM gateway: `192.168.122.1`
- Wazuh endpoint agent name: `Windows-10-Lab`

This topology is sufficient for centralized monitoring and controlled telemetry generation. It does not provide an Internet-facing security perimeter or an external SIEM integration.

## Wazuh Installation

The initial Wazuh 5.1.0 installation assets returned HTTP 403. For a stable lab deployment, the Wazuh 5.0.0 installation assistant was used instead.

```bash
curl -fL -o wazuh-install.sh \
  https://packages.wazuh.com/production/5.x/installation-assistant/wazuh-install-5.0.0.sh

bash wazuh-install.sh -V

sudo bash wazuh-install.sh -a
```

The first command downloads the official installation assistant. The `-V` option checks the installer version before the all-in-one installation begins. The final command installs and starts the Wazuh Dashboard, Indexer, and Manager components.

After installation, the dashboard was reached through the local lab network using the Wazuh server address. No credentials or administrative passwords are included in this documentation.

## Windows Agent Deployment

The Windows 10 endpoint was enrolled as a Wazuh Agent using the Windows 64-bit MSI for Wazuh Agent 5.0.0. The manager address was configured as `192.168.122.99`, and the agent name was set to `Windows-10-Lab`.

After enrollment, the Wazuh Agent service was started and the endpoint was verified in the Wazuh Dashboard.

![Windows 64-bit Wazuh Agent installer](../../assets/images/post_1/windows-agent-installer.png)

_The Windows 64-bit Wazuh Agent 5.0.0 MSI was selected for the endpoint._

![Windows agent configuration](../../assets/images/post_1/windows-agent-configuration.png)

_The Wazuh Agent configuration records the Windows endpoint enrollment._

![Wazuh Windows agent deployment page](../../assets/images/post_1/agent-deployment-page.png)

_The Wazuh deployment page was used to prepare and verify endpoint enrollment._

Enrollment tokens and agent keys are intentionally omitted.

## Sysmon Installation and Configuration

Sysmon was downloaded from Microsoft's official Sysinternals website and installed from `C:\Sysmon`.

```powershell
.\Sysmon64.exe -accepteula -i
```

The command accepts the Sysinternals license terms, installs the Sysmon service and driver, and starts event collection. Sysmon Operational events can be inspected after the service is running.

![Successful Sysmon installation](../../assets/images/post_1/sysmon-installation-success.png)

_The Sysmon installation completed and registered the Sysmon service._

The Wazuh Agent was configured in:

```text
C:\Program Files (x86)\ossec-agent\ossec.conf
```

The following local file stanza was added inside the existing `<ossec_config>` element:

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

This configuration tells the Wazuh Agent to collect events from the Sysmon Operational event channel. The agent was then restarted:

```powershell
Restart-Service -Name WazuhSvc
Start-Sleep -Seconds 5

Select-String -Path "C:\Program Files (x86)\ossec-agent\ossec.log" `
  -Pattern "Sysmon|Analyzing event log"
```

`Restart-Service` applies the updated agent configuration. `Start-Sleep` provides time for the service to initialize. `Select-String` checks the agent log for Sysmon collection and event-channel analysis messages.

![Sysmon Operational event collection](../../assets/images/post_1/sysmon-event-logs.png)

_Sysmon Operational events confirm that process telemetry is available on the Windows endpoint._

## Collecting Windows Telemetry

A benign Notepad process was started to validate process-creation event collection:

```powershell
Start-Process notepad.exe
```

The local event channel was queried for recent Sysmon Event ID 1 records:

```powershell
Get-WinEvent -FilterHashtable @{
  LogName = "Microsoft-Windows-Sysmon/Operational"
  Id = 1
} -MaxEvents 3 |
  Format-List TimeCreated, Id, Message
```

The Wazuh Discover interface was then searched with:

```text
process.name:"notepad.exe"
```

The event was visible with process and host context.

![Notepad Sysmon event](../../assets/images/post_1/wazuh-sysmon-notepad-event.png)

_A benign Notepad process generated a Sysmon process-creation event that was visible in Wazuh._

This test established a baseline that the Windows endpoint was sending process telemetry before the custom detection work began.

## PowerShell EncodedCommand Simulation

For the controlled detection test, a harmless PowerShell command was created and converted to UTF-16LE Base64:

```powershell
$command = 'Write-Output "SOC Lab PowerShell Test"'

$encoded = [Convert]::ToBase64String(
  [Text.Encoding]::Unicode.GetBytes($command)
)

Start-Process powershell.exe `
  -ArgumentList "-NoProfile -EncodedCommand $encoded"
```

The first line creates a harmless command that prints a lab label. The second line converts the command's Unicode/UTF-16LE bytes to Base64, and the third starts a new PowerShell process with `-EncodedCommand`.

Encoded command-line arguments are relevant to SOC threat hunting because adversaries can use encoding to obscure commands from basic text inspection. Here, the technique was used only as a benign process-execution simulation.

The payload was decoded locally as validation:

```powershell
[Text.Encoding]::Unicode.GetString(
  [Convert]::FromBase64String(
    'VwByAGkAdABlAC0ATwB1AHQAcAB1AHQAIAAiAFMATwBDACAATABhAGIAIABQAG8AdwBlAHIAUwBoAGUAbABsACAAVABlAHMAdAAiAA=='
  )
)
```

The decoded command was:

```text
Write-Output "SOC Lab PowerShell Test"
```

![PowerShell Base64 decoding](../../assets/images/post_1/powershell-base64-decoding.png)

_The Base64 payload was decoded back to the harmless lab command._

## Threat Hunting with Wazuh

The process event was searched in Wazuh Discover:

```text
process.name:"powershell.exe" AND process.command_line:*EncodedCommand*
```

The event included fields useful for analyst triage:

- `event.code: 1`
- `event.dataset: sysmon`
- `process.name: powershell.exe`
- `process.command_line` containing `-NoProfile -EncodedCommand`
- `process.parent.name: powershell.exe`
- `process.executable: C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe`
- `user.name: Student`
- `host.name: DESKTOP-H7ATKHL`
- `event.outcome: success`
- `wazuh.agent.version: v5.0.0`
- `wazuh.protocol.location: EventChannel`

Together, these fields show what process ran, how it was launched, on which host and account it ran, whether the event indicates success, and how Wazuh received it.

![Wazuh PowerShell EncodedCommand events](../../assets/images/post_1/wazuh-powershell-encodedcommand-events.png)

_Wazuh Discover returned the encoded PowerShell process event and its process fields._

![Encoded PowerShell event details](../../assets/images/post_1/wazuh-powershell-encoded-command.png)

_The event details expose the process name and EncodedCommand argument._

## Building a Custom Integration

A custom integration named `powershell-encodedcommand` was created in Wazuh Ruleset Management:

- Category: System Activity
- Title: `powershell-encodedcommand`
- Author: SOC Lab
- Mode: user-managed
- Status: Enabled

The integration organizes custom log sources and detection content. It also provides a link between the incoming event category and the custom decoder and detector configuration.

![Custom PowerShell integration](../../assets/images/post_1/powershell-custom-integration.png)

_The enabled custom integration provides a dedicated scope for the PowerShell EncodedCommand content._

## Creating Root and Child Decoders

### Root decoder

The root decoder was named `decoder/core-wazuh-message/0`. It processes the raw JSON stored in `event.original` and makes it available in a temporary object:

```yaml
name: decoder/core-wazuh-message/0
enabled: true

metadata:
  title: Wazuh message decoder
  author: Wazuh, Inc.
  description: Base decoder for processing JSON events.
  documentation: ""
  references: []
  supports: []

normalize:
  - map:
      - _tmp_json: parse_json($event.original)
```

A root decoder has no parent. It provides the base JSON parsing step from which child decoders can extract normalized fields.

![Root decoder configuration](../../assets/images/post_1/powershell-root-decoder-configuration.png)

_The root decoder parses the incoming JSON event before specialized decoding begins._

![Root decoder promoted](../../assets/images/post_1/powershell-root-decoder-promoted.png)

_The root decoder was promoted into the test workflow._

### Child decoder

The child decoder is `decoder/powershell-encodedcommand/0` and inherits the root decoder through `parents`:

```yaml
id: e56a0915-f1b9-4eb1-91f1-624fcbdf5a25
name: decoder/powershell-encodedcommand/0
enabled: true

metadata:
  title: PowerShell EncodedCommand Decoder
  author: SOC Lab
  description: Extracts PowerShell process fields from JSON events.
  references: []
  supports: []
  date: 2026-12-25T14:47:15Z
  modified: 2026-12-25T15:15:33Z

parents:
  - decoder/core-wazuh-message/0

check:
  - _tmp_json.process.name: string_eq("powershell.exe")

normalize:
  - map:
      - process.name: $_tmp_json.process.name
      - process.command_line: $_tmp_json.process.command_line
```

The parent relationship means the root decoder runs first. The child decoder then validates that `_tmp_json.process.name` equals `powershell.exe` before copying `process.name` and `process.command_line` into normalized ECS-style fields.

## JSON Event Normalization

The custom log test confirmed both decoder names:

```text
decoder/core-wazuh-message/0
decoder/powershell-encodedcommand/0
```

The successful test produced normalized process fields:

```json
{
  "process": {
    "name": "powershell.exe",
    "command_line": "powershell.exe -NoProfile -EncodedCommand ..."
  }
}
```

Normalization is important because the custom rule can then evaluate stable field names rather than parsing raw event text.

![Custom log test successful normalization](../../assets/images/post_1/powershell-custom-log-test-normalization.png)

_The custom log test showed successful JSON parsing and normalization._

![Decoder test success](../../assets/images/post_1/powershell-decoder-test-success.png)

_The Log Test identified the root and child decoders for the encoded PowerShell event._

![Detection-rule normalization test](../../assets/images/post_1/powershell-detection-rule-normalization-test.png)

_The normalized event was suitable for evaluation by the custom detection rule._

## Developing a Custom Detection Rule

The custom rule was defined with the following YAML:

```yaml
metadata:
  title: PowerShell EncodedCommand Execution
  author: SOC Lab
  description: Detects PowerShell processes launched with the EncodedCommand parameter.

status: test
level: medium
enabled: true

logsource:
  product: powershell-encodedcommand
  category: process_creation

detection:
  selection:
    process.name: powershell.exe
    process.command_line|contains: "-EncodedCommand"
  condition: selection

tags:
  - attack.execution
  - attack.t1059.001

falsepositives:
  - Legitimate administrative scripts using encoded PowerShell commands

mitre:
  tactic:
    id:
      - TA0002
    name:
      - Execution
  technique:
    id:
      - T1059
    name:
      - Command and Scripting Interpreter
  subtechnique:
    id:
      - T1059.001
    name:
      - PowerShell
```

The `selection` requires both a process name of `powershell.exe` and an `-EncodedCommand` substring in the command line. The rule is assigned Medium severity and maps to ATT&CK Execution/T1059.001.

The false-positive section notes that legitimate administrators may use encoded commands. Encoded command usage alone is therefore a suspicious behavior signal, not proof of malicious intent.

![Custom detection rule](../../assets/images/post_1/powershell-encodedcommand-detection-rule.png)

_The detection rule editor contains the process name, command-line condition, severity, and ATT&CK mapping._

## MITRE ATT&CK Mapping

The rule is mapped as follows:

- Tactic: Execution — `TA0002`
- Technique: Command and Scripting Interpreter — `T1059`
- Sub-technique: PowerShell — `T1059.001`

This mapping describes the observed behavior. It does not assert that the harmless test was part of a confirmed intrusion or that a specific adversary used the technique.

## Creating and Activating a Custom Detector

The custom detector was configured with:

- Name: `powershell-encodedcommand-detector`
- Integration: `powershell-encodedcommand`
- Space: Custom
- Data source: `wazuh-events-v5-system-activity`
- Schedule: every 1 minute
- Description: Detects PowerShell EncodedCommand executions using custom Wazuh rules
- Rules: 1
- Status: Active

The detector periodically evaluates matching events from the selected Wazuh data source. The one-minute schedule creates a short operational delay between event ingestion and detection output.

![Detector data source configuration](../../assets/images/post_1/powershell-detector-data-source.png)

_The active detector uses the Wazuh system-activity data source and one active custom rule._

The detector contains one active rule:

```text
PowerShell EncodedCommand Execution
Level: Medium
Space: Custom
```

## Testing the Detection Rule

Before activation, the rule was promoted from Draft to Test and then to Custom. The rule test input contained the normalized process fields:

![Detection rule test input](../../assets/images/post_1/powershell-rule-test-input.png)

_The rule test used a PowerShell process event as its input._

The Log Test result was:

```text
1 rule evaluated
1 matched
process.name matched 'powershell.exe'
process.command_line matched '*-EncodedCommand*'
```

The rule ID was:

```text
3e685b00-6c25-495c-be9d-56c0c025d2ee
```

![EncodedCommand rule match](../../assets/images/post_1/powershell-encodedcommand-rule-match.png)

_A successful test showed that both rule conditions matched the normalized event._

![Rule promoted to Test](../../assets/images/post_1/powershell-rule-promoted-to-test.png)

_The custom rule was promoted to Test before it moved into the Custom rule space._

The rule match is evidence that the decoder and rule pipeline works together: JSON parsing produced the normalized fields, and the detector could evaluate both conditions.

## Real Finding Validation

A second harmless test reproduced the detection with a different print command:

```powershell
$command = 'Write-Output "SOC Lab Detection Test"'

$encoded = [Convert]::ToBase64String(
  [Text.Encoding]::Unicode.GetBytes($command)
)

Start-Process powershell.exe `
  -ArgumentList "-NoProfile -EncodedCommand $encoded"
```

The Threat Hunting dashboard showed:

- Critical: 0
- High: 0
- Medium: 1
- Low: 0
- Informational: 0

Additional finding evidence showed:

- Integration: `windows`
- Rule: `PowerShell EncodedCommand Execution`
- Count: 1
- Agent: `DESKTOP-H7ATKHL`
- MITRE category: Command and Scripting Interpreter

![Wazuh PowerShell detection results](../../assets/images/post_1/wazuh-powershell-detection-results.png)

_Threat Hunting reported one Medium-level finding after the benign second simulation._

![Final PowerShell finding details](../../assets/images/post_1/wazuh-powershell-finding-details.png)

_The final finding links the event to the custom rule and the Windows endpoint._

The result demonstrates end-to-end detection of the tested behavior. It does not prove malicious activity and must not be interpreted as an intrusion finding.

## Security Analysis and False Positives

This detection is intentionally narrow but still requires contextual analyst review:

- Encoded PowerShell can be used legitimately by administrators.
- Parent process context, user identity, host role, command payload, and network activity can help determine intent.
- The command line should be decoded before an analyst concludes whether it is suspicious.
- Repeated execution, unusual parent processes, unknown users, and execution from user-writable paths increase concern.
- Additional controls should correlate the event with script-block logging, process ancestry, authentication events, and network telemetry.

Future improvements could include:

- Excluding known administrative automation through a documented allowlist.
- Increasing confidence when execution is paired with suspicious parent processes.
- Decoding and searching the payload as a separate detection field.
- Correlating PowerShell network connections and file operations.
- Retesting the rule against benign and suspicious process-creation samples.

## Challenges and Troubleshooting

### Wazuh 5.1.0 installer HTTP 403

The attempted Wazuh 5.1.0 installation assets were unavailable with HTTP 403. The successful deployment used the 5.0.0 installation assistant rather than treating the failed download as a working installation.

### Custom decoder promotion

The root and child decoders were validated by using the Log Test view. The test was not considered successful until the output showed both decoder names and normalized `process.name` and `process.command_line` fields.

### Standard-space rule test

The custom rule was initially absent from the Standard rulespace, which makes sense for content intended for the Custom rulespace. The custom integration, custom rule, and custom detector were kept together in the intended scope.

![Standard-space no-match result](../../assets/images/post_1/powershell-logtest-standard-space-no-match.png)

_The Standard rulespace test did not match the custom content, confirming that it was scoped under Custom._

### Agent and event-channel troubleshooting

The Wazuh Agent log was checked after restarting the service. This helped verify that the Sysmon event channel was being analyzed rather than assuming collection from the endpoint registration alone.

## Lessons Learned

- Successful endpoint enrollment is separate from successful log collection.
- Sysmon Operational event-channel configuration should be verified directly.
- Base64 decoding is useful for understanding intent, but it is not enough to classify an event as malicious.
- A root decoder and child decoder provide a clear parsing and normalization pipeline.
- Detection logic should be tested after normalization, not only against raw event text.
- Rule promotion and detector configuration are distinct steps.
- A finding proves that a detection matched; analyst context determines whether it is a security incident.
- A documented test environment is as important as the screenshots because it lets another analyst repeat the workflow.

## Limitations

The lab uses a single Windows endpoint and one controlled detection scenario. It does not cover every Sysmon event type, all Wazuh rules, Windows authentication telemetry, network detection, or end-to-end incident response.

The threat hunting result also reflects a planned benign test and a one-minute detector schedule. It does not demonstrate malicious behavior, campaign attribution, or a complete SOC monitoring platform.

## Conclusion

This project connects Linux virtualization, Wazuh SIEM, Windows endpoint telemetry, Sysmon, custom JSON decoding, Sigma-style rule logic, MITRE ATT&CK, and a scheduled custom detector.

The strongest evidence is the complete pipeline: the Windows endpoint collected a Sysmon process event, Wazuh normalized it through the custom decoder chain, a custom rule matched `powershell.exe` with `-EncodedCommand`, and the active detector generated one Medium-level finding from a second benign test.

The lab provides a practical portfolio example of SOC data engineering and detection validation. It clearly distinguishes a technical detection match from a real-world attack claim.
