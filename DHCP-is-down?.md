## Bob stole the DHCP server and we have to fix it?

### Plan of action

1. assess the current situation and which machines are down, (Just wks02 in this instance)
2. Use File Server as new DHCP server: [this guide for reference](https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/quickstart-install-configure-dhcp-server?tabs=gui)
3. Ensure that it is Authorized in AD
4. Celebrate that you dont get fired

### First Steps to enable DHCP (Core)

- Use PowerShell on the File Server and run command `Install-WindowsFeature DHCP -IncludeManagementTools`
- Run Command in PowerShell `Add-DHCPServerInDC`and check the output with `Get-DhcpServerInDC`
- Output should look like this:
- `IPAddress     DnsName` 
- `---------     -------`
- `10.0.5.8      fs01.liam.liam.local`
- Now set the scope by using the command `Add-DhcpServerv4Scope -Name "[Chose a name]" -StartRange [Starting IP] -EndRange [Ending IP] -SubnetMask [Subnet]`
- Then set the dns and default gateway `Set-DhcpServerv4OptionValue -dnsserver [DNS IP] -dnsdomain [Domain name] -router [Gateway IP]`

### Setting up DHCP (AD server)

- In the ad server, go to manage and select **Add Roles and Features**
- Keep the default options until you get to Server Selection, where you select the file server (fs01)
- And in Server Roles, select **DHCP Manager** if not already installed and follow the rest of the prompts and install
- Then go to tools > dhcp and manage the dhcp server from there and check your work and make sure your ranges are correct and the file server is authenticated as a dhcp server.


### Checking Your work
- Go to the afflicted workstation(s) and open <del>CMD</del>**POWERSHELL**
- Type these commands
<p>
> ipconfig /release
</p>
<p>
> ipconfig /renew
</p>
<p>
> ipconfig /all
</p>

- And the machine should regain internet access again, and hopefully you keep your job


