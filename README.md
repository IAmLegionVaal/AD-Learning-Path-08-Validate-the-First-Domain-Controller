# AD Learning Path 08 — Validate the First Domain Controller

> **Level:** Beginner  
> **Series:** Activity 8 of 64

## Objective
Validate AD DS, DNS, SYSVOL, Netlogon, time, services, FSMO roles, and event logs before joining any client.

## Prerequisites
- Activity 07 completed
- Domain Administrator PowerShell
- No unresolved promotion errors

## Procedure
1. Run `dcdiag` general and DNS tests.
2. Verify core services, SYSVOL and NETLOGON shares, DNS zones, SRV records, directory partitions, and FSMO ownership.
3. Review Directory Service, DNS Server, DFS Replication, and System logs for recurring critical/error events.
4. Record every failure and corrective action. Do not continue until core health passes.

## Implementation and validation
```powershell
dcdiag.exe /v
dcdiag.exe /test:DNS /v
repadmin.exe /replsummary
repadmin.exe /showrepl
Get-Service ADWS,DNS,DFSR,KDC,Netlogon,NTDS,W32Time
Get-SmbShare -Name SYSVOL,NETLOGON
Get-ADRootDSE
netdom.exe query fsmo
Resolve-DnsName dc01.corp.lab
Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.corp.lab
Resolve-DnsName -Type SRV _kerberos._tcp.corp.lab
Get-DnsServerZone | Select-Object ZoneName,ZoneType,IsDsIntegrated,DynamicUpdate
w32tm.exe /query /status
```

Expected state: core services running, SYSVOL/NETLOGON present, AD-integrated DNS zones healthy, LDAP/Kerberos SRV records resolving, time synchronized, and no unexplained `dcdiag` failures.

## Evidence
Save full `dcdiag` and DNS test output, service state, shares, SRV lookups, time status, event-log summary, identified root causes, remediation, and final pass/fail result under `evidence/`.

## Troubleshooting
- Advertising failure: inspect Netlogon, DNS registration, and SYSVOL readiness.
- DNS test failure: ensure the NIC uses internal DNS and restart Netlogon after registration.
- Kerberos errors: validate DNS and time before resetting any accounts.

## Security notes
A successful sign-in alone is not health evidence. Do not suppress errors without documenting root cause. Sanitize event exports before publishing.

## Rollback
No cleanup. Preserve the validated baseline. A lab checkpoint may be short-lived, but it is not a supported AD backup.

## References
- Microsoft Learn: `dcdiag`
- Microsoft Learn: `repadmin`
- Microsoft Learn: Active Directory DNS records

## Next activity
`AD-Learning-Path-09-Install-a-Windows-Client`
