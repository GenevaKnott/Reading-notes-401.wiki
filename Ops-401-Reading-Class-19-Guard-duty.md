### Readings: Cloud Detective

[Guard Duty](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html)

AWS GuardDuty is a threat detection service provided by Amazon Web Services (AWS). It uses machine learning and other intelligent techniques to monitor and analyze data from various AWS sources such as CloudTrail logs, VPC Flow logs, and DNS logs. It then uses this data to identify threats such as malicious activity, unauthorized access, and data exfiltration attempts. It uses threat intelligence feeds, such as lists of malicious IP addresses and domains, and machine learning to identify unexpected, potentially unauthorized, and malicious activity within your AWS environment.

1. What are some of the IoCs that GuardDuty can detect?

    
    AWS GuardDuty can detect various types of Indicators of Compromise (IoCs) related to potential security threats in your AWS environment. Some of the IoCs that GuardDuty can detect include:

    + Malware and trojans: GuardDuty can identify the presence of malware or trojans on your EC2 instances or in your S3 buckets.

    + Unusual API calls: GuardDuty can detect unusual API calls or suspicious API activity, which may indicate unauthorized access or a potential cyber attack.

    + Unauthorized access: GuardDuty can identify unauthorized access attempts, such as attempts to log in to your AWS account from unusual locations or with incorrect credentials.

    + DNS requests: GuardDuty can detect suspicious DNS requests, such as requests to known malicious domains or requests that are part of a command-and-control infrastructure.

    + Port scans: GuardDuty can identify port scans or other network reconnaissance activity, which may indicate an attacker trying to identify potential vulnerabilities in your system.

    + Data exfiltration: GuardDuty can detect attempts to exfiltrate data from your system, such as attempts to upload large amounts of data to an external location.


2. What are some of the data sources which GuardDuty can use?

    AWS GuardDuty can use various data sources such as CloudTrail logs, VPC Flow logs, DNS logs, CloudFormation logs, AWS Config logs, and AWS Security Hub findings to detect potential security threats in your AWS environment.

3. How does GuardDuty use access behavior to spot potential malicious activity?

    AWS GuardDuty uses access behavior analysis to spot potential malicious activity in your AWS environment. It does this by analyzing and monitoring the access patterns of users, roles, and services within your AWS environment. GuardDuty creates a baseline of "normal" access patterns and then looks for deviations from that baseline. 


### Videos I watched:

[AWS Threat Detection](https://www.youtube.com/watch?v=czsuZXQvD8E)
