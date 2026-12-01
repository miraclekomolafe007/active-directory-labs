# Active Directory Labs

Hands-on Active Directory labs I built in a virtual machine: a domain admin account, DHCP, and bulk user creation with PowerShell. Each folder has its own step-by-step walkthrough with screenshots.

**Lab environment:** Oracle VirtualBox, Windows Server 2019.

| # | Lab | What it covers |
|---|---|---|
| 01 | [Create a domain admin account](01-create-domain-admin-account/) | Create an `ADMINS` organizational unit, create an admin user, add it to the Domain Admins group, and sign in with it. |
| 02 | [Install and configure DHCP](02-install-configure-dhcp/) | Install the DHCP role, then create and configure a scope: address range, lease time, default gateway and parent domain. |
| 03 | [Bulk-create 1,000 users with PowerShell](03-bulk-create-1000-users-powershell/) | Use a PowerShell script and a list of 1,000 names (plus one real name) to create the users in an organizational unit, and check the result in Active Directory. |

## Notes

- These are practice labs on a disposable VM, not production settings.
- The walkthrough screenshots are hosted on imgur and linked from each README. If an image does not load, the link has expired.
- `03-bulk-create-1000-users-powershell` contains a throwaway default password in the scripts. Change it before any real use.

## More from me

- [Azure Virtual WAN with Entra group-based VPN pools](https://github.com/miraclekomolafe007/vwan-p2s-entra-group-pools)
- [Azure private batch release lab (WireGuard, private endpoint, managed identity)](https://github.com/miraclekomolafe007/azure-private-batch-release-lab)
- [Cybersecurity portfolio](https://github.com/miraclekomolafe007/Cybersecurity-Portfolio)
