## Bob stole the DHCP server and we have to fix it?

### Plan of action

1. assess the current situation and which machines are down, (Just wks02 in this instance)
2. Use File Server as new DHCP server
3. Ensure that it is Authorized in AD
4. Celebrate that you dont get fired

### Steps to enable DHCP

- Use PowerShell on the File Server and run command `Install-WindowsFeature DHCP -IncludeManagementTools`
- Run Command in PowerShell `Add-DHCPServerInDC`and check the output with `Get-DhcpServerInDC`
- Output should look like this:
- `IPAddress     DnsName` 
- `---------     -------`
- `10.0.5.8      fs01.liam.liam.local`
- Now set the scope by using the command `Add-DhcpServerv4Scope -Name "[Chose a name]" -StartRange [Starting IP] -EndRange [Ending IP] -SubnetMask [Subnet]`
- Then set the dns and default gateway `Set-DhcpServerv4OptionValue -dnsserver [DNS IP] -dnsdomain [Domain name] -router [Gateway IP]`