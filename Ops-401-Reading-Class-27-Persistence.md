### Readings: Persistence

[Hacking with Empire](https://www.hackingarticles.in/hacking-with-empire-powershell-post-exploitation-agent/)

PowerShell Empire No Longer Maintained

While no longer maintained by its original creator as of writing, PowerShell Empire has been forked many times and was used by nation state actors from 2015-2019. The PowerShell Empire project is now actively maintained by BC Security. As you read this article, take note of its original purpose as well as the tactical advantages offered to its users.


1. What is one of the major advantages of PowerShell Empire?

    One major advantage of PowerShell Empire is its ability to facilitate post-exploitation activities and maintain persistence within compromised systems. It offers cross-platform compatibility, extensive module library, integration with PowerShell, multi-user collaboration, and evasion techniques.  PowerShell Empire can be misused, and should implement strong security measures to prevent unauthorized use.

2. What are some of the APT groups that have been known to use PS Empire and into which step of the 
Cyber Kill Chain does the use of PS Empire fall?

    APT groups such as APT29 (Cozy Bear), APT33 (Elfin), APT34 (OilRig), and APT41 (Winnti Group) have been known to use PowerShell Empire. The use of PowerShell Empire falls within the later stages of the Cyber Kill Chain, specifically in the "Command and Control" and "Actions on Objectives" steps.
    PowerShell Empire is often employed by threat actors to maintain persistence, conduct reconnaissance, lateral movement, privilege escalation, data exfiltration, and other post-exploitation activities. It helps attackers establish command and control channels and execute malicious actions to achieve their objectives within the compromised environment.

3. What are the four main components needed to pull off an attack using PS Empire?

    Listener: the listener is a process which listens for a connection from the machine we are attacking. This helps Empire send the loot back to the attacker’s computer.
    
    Stager: A stager is a snippet of code that allows our malicious code to be run via the agent on the compromised host.
    
    Agent: An agent is a program that maintains a connection between your computer and the compromised host.
    
    Module: These are what execute our malicious commands, which can harvest credentials and escalate our privileges as mentioned above.



 



 ### Things I want to Know more about?