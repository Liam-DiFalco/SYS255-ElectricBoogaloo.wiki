# Using a Windows AD server to create a file server (Windows Server Core)

**Adding GPO to my AD Server**
***
_Steps_
1. Open Group Policy Management Console in AD server
2. Find the OU containing the users for the group and users you would like to add the group policy too
-- In my case I put the GP in the SYS255 OU
3. Right-Click the OU and select "Create a GPO in this domain, and Link it here..." and create the GPO
4. right click to Edit the GPO and navigate to User Configuration -> Preferences -> Windows Settings -> Drive Maps
5. Create a new Mapped Drive by right clicking and selecting new
6. Use the GUI to create the drive how you would (name, file path, drive letter, whether to show or hide the drive)
7. Go to common, then select "Run in logged-on user's security context (user policy option)" as well as Item-Level Targeting
8. Select the option that says targeting, which will bring up the targeting editor, then select the box on the right-hand side that is just three dots
9. Then in the bottom window scroll down to the OU containing the group that you want the GP to apply too.
10. Make sure everything is confirmed and applied, and go to a client machine and either restart it or use the command gpupdate /force
11. At this point the group policy should be applied.
***

**Takeaways From this lab**
- This lab educated me on the solumn fact that Windows Server is going to cause you issues, because of the fact that its Windows
- Jokes aside this lab was incredibly informational on Network Resource management as well as User-Group management, teaching me how to provide resources to whoever needs it, as well as denying access to those who dont.
- Also using windows in a completely terminal based application like Windows Core is a new skill, while not completely different than just using cmd, tools like netsh and sconfig are incredibly useful tools to have in my administration toolbox
