# akash-endpoint-lab

Endpoint security lab for B9CY110 (Larkspur Retail Group scenario), built by Akash.
Wazuh SIEM + Windows and Linux endpoints + a dockerized AI triage and remediation stack.

| Host | IP | Role |
| --- | --- | --- |
| AKASH-SIEM | 10.10.50.10 | Wazuh 4.14 all-in-one, chrony NTP server, Docker AI stack |
| akash-lnx01 | 10.10.50.20 | Ubuntu 24.04 endpoint (auditd, Wazuh agent, akash-ar.py) |
| AKASH-WIN01 | 10.10.50.30 | Windows endpoint (Sysmon, PowerShell logging, Wazuh agent) |

## Repository layout

```
linux/akash-lab.rules                 auditd rules for akash-lnx01
windows/enable-logging.ps1            audit policy, PowerShell logging, Sysmon install
wazuh/agent.conf                      centralised agent config (auditd, Sysmon, PowerShell channels)
wazuh/rules/akash_rules.xml           custom detections 100100-100300
wazuh/active-response/akash-ar.py     allowlisted remediation script (block/unblock IP, lock/unlock user)
soar/docker-compose.yml               Ollama + triage + runner
soar/triage/app.py                    reads alerts.json, LLM summary/risk, forwards to runner
soar/runner/runner.py                 allowlist playbooks, approval CLI, Wazuh API calls, audit log
soar/runner/allowlist.json            the only playbooks that can ever run
simulations/linux-sim.sh              benign simulations S2-S5 + cleanup
simulations/windows-sim.ps1           benign simulations S1, S6-S8 + cleanup
```

## Runbook: start the stack and reproduce the demo

1. Start VMs in order: AKASH-SIEM, then akash-lnx01 and AKASH-WIN01. Wait 3 minutes.
2. On AKASH-SIEM check the SIEM:
   ```bash
   sudo systemctl status wazuh-manager wazuh-indexer wazuh-dashboard --no-pager | grep Active
   sudo /var/ossec/bin/agent_control -l        # both agents Active
   chronyc clients                              # 10.10.50.20 and 10.10.50.30 listed
   ```
3. Start the AI stack:
   ```bash
   cd ~/akash-endpoint-lab/soar
   docker compose --profile llm up -d --build   # or: docker compose up -d --build  (AI_MODE=rules)
   docker compose ps
   docker compose logs -f triage runner
   ```
4. Run the simulations (see the guide): Windows `.\windows-sim.ps1 s1`, `s6`, `s7`, `s8`;
   Linux `./linux-sim.sh s2` (as akash_test), `s3`, `s4`, `s5`.
5. Watch alerts in Wazuh: Threat Hunting -> filter `rule.groups: akash_lab`.
6. Review and approve actions:
   ```bash
   docker compose exec runner python /app/runner.py list
   docker compose exec runner python /app/runner.py approve <id> --by akash
   docker compose exec runner python /app/runner.py rollback <id> --by akash
   tail -n 20 data/audit.jsonl
   ```
7. Reset the lab: `./simulations/linux-sim.sh cleanup` and `.\windows-sim.ps1 cleanup`.

## Safety

No malware is used. All simulations are benign and reversible. The LLM cannot run commands;
only `runner` can act, only through `akash-ar.py`, only with the four allowlisted actions,
and never against protected IPs (10.10.50.1, 10.10.50.10) or users (root, akash, wazuh).

## Open-source tools acknowledged

Wazuh, Sysmon (Microsoft Sysinternals), SwiftOnSecurity sysmon-config, auditd, chrony,
Docker, Ollama, Qwen2.5 model, Python, Oracle VirtualBox, Ubuntu.
Generative AI (Claude) was used to plan lab steps and draft scripts; all builds and tests were done by me.
