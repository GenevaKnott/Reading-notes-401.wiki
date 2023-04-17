### Cloud Security Principles and Frameworks

[Compute Abstractions on AWS: A Visual Story](https://aws.amazon.com/blogs/architecture/compute-abstractions-on-aws-a-visual-story/)


1. Explain the levels of abstraction in AWS to someone without a technical background.

    Physical Server: Imagine a traditional kitchen in a restaurant. A physical server in AWS is like having a dedicated kitchen with all the appliances and tools you need to cook a meal. Just like you have full control over the kitchen and can customize it to your liking, a physical server in AWS gives you complete control over the hardware resources, such as CPU, memory, and storage, but requires manual setup and management.

    Virtual Machine (VM): Now, imagine you have a modular kitchen setup where you can quickly assemble and disassemble different appliances as needed. A VM in AWS is similar to a virtual kitchen that runs on a physical server but provides an isolated and customizable environment for running multiple virtual kitchens (VMs) on the same physical server. Each virtual kitchen can have its own operating system, applications, and settings, just like a VM in AWS can run its own operating system and software stack, but can be easily created, modified, or deleted without affecting the underlying physical server.

    Container: Continuing with the cooking analogy, a container in AWS is like having a ready-made meal prep container that includes all the ingredients and cooking instructions in a self-contained package. Just like a container in AWS is a lightweight and portable unit that encapsulates an application and its dependencies, a meal prep container contains all the components needed to cook a specific meal, such as ingredients, spices, and cooking instructions, in a self-contained package. Containers are designed to be highly portable and can be run consistently across different environments, making it easier to deploy and manage applications in a consistent and reproducible way.

    Function: Finally, imagine you have a personal chef who can cook individual dishes for you on-demand, without needing a dedicated kitchen or meal prep container. A function in AWS, also known as serverless computing or Function-as-a-Service (FaaS), is similar to having a personal chef who can execute small, self-contained pieces of code in response to specific events or triggers. Functions in AWS allow you to run code snippets or functions without having to manage the underlying infrastructure, scaling automatically based on demand, just like a personal chef who can cook individual dishes for you without the need for a dedicated kitchen or meal prep container.  

2. What are the control plane and data plane responsible for in container abstraction?

    A containers control plane that is responsible for exposing the API and interfaces to define, deploy, and lifecycle containers. This is also sometimes referred to as the container orchestration layer.

    A containers data plane that is responsible for providing capacity (as in CPU/Memory/Network/Storage) so that those containers can actually run and connect to a network. From a practical perspective this is typically a Linux host or less often a Windows host where the containers get started and wired to the network.

3. Where does AWS Lambda fall in the layers of abstraction and what makes it so special?

    Lambda is an execution environment that allows an AWS customer to run a single function and is considered apart of the fucntion abstraction. 


### I reviewed the Following:

[13 Compliance Frameworks For Cloud-Based Organizations](https://www.horangi.com/blog/13-compliance-frameworks-for-cloud-based-organizations)

[Welcome to the Cloud Security Alliance](https://cloudsecurityalliance.org/)

[Cloud Controls Matrix (CCM)](https://cloudsecurityalliance.org/research/cloud-controls-matrix/)

[CSA Security Guidance for Critical Areas of Focus in Cloud Computing](https://cloudsecurityalliance.org/research/guidance/)
