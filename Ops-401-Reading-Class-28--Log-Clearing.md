### Readings: Log Clearing

[Ethical Hacking: Log tampering 101](https://resources.infosecinstitute.com/topic/ethical-hacking-log-tampering-101/)

There is a four-step process to covering your tracks by tamping with logs that hackers know like the back of their hand. These steps are:

+ Disable auditing
+  Clearing logs
+ Modifying logs
+ Erasing command history




1. Explain some specifics of why a hacker might want to clear log files to a family member. Do not use the example from the article.

2. What are three methods by which you can clear logs in a Windows system?

   **Clearlogs.exe** To run the file, enter the following into a command line prompt:

    + clearlogs.exe -sec
    +    This will clear security logs on the target system. To verify if it has worked, open Event Viewer and check the security logs. 


    **Meterpreter**: advanced payload is a type of shell to help clear all logs in Windows system. Use a Meterpreter command prompt and enter the following command:

    + Meterpreter > clearev
    
    
    **Windows Event Viewer**: Even if auditing has been disabled, clear logs in Windows Event Viewer, actions like disabling auditing will display as an event. 
    
    note: To perform, navigate to Event Viewer under Windows Logs in the folder tree. In the left-hand pane, right-click on the type of logs you want to clear and select Clear All Events


3. What are the four steps in the process of covering your tracks.

+ Disbale auditing 
+ clearing logs
+ Modifying logs
+ Erasing command history


 
### Material I reviewed:

[Guide to Data-Centric System](https://csrc.nist.gov/publications/detail/sp/800-154/draft#pubs-abstract-header)


 ### Things I want to Know more about?