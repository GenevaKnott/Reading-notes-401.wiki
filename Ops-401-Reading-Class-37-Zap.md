### Readings:Automated AppSec with ZAP

[ZAP](https://www.zaproxy.org/getting-started/)


1. What are the three common stages of the Penetration Testing process and what tasks are performed at each one?

    **Explore –** The tester attempts to learn about the system being tested. This includes trying to determine what software is in use, what endpoints exist, what patches are installed, etc. It also includes searching the site for hidden content, known vulnerabilities, and other indications of weakness.

    **Attack –** The tester attempts to exploit the known or suspected vulnerabilities to prove they exist.

    **Report –** The tester reports back the results of their testing, including the vulnerabilities, how they exploited them and how difficult the exploits were, and the severity of the exploitation.

2. Explain a “main-in-the-middle proxy” in non-technical terms.

    You want to send a secret message to your friend using a messenger. You write the message on a piece of paper and put it in an envelope. But there's a clever person in the middle who wants to read your message.

    This person secretly opens the envelope, reads your message, and then writes a different message pretending to be you. They seal the envelope again and give it to the messenger. The messenger delivers the envelope to your friend, who thinks the message is from you and believes what it says.

    This is similiar hen you visit a website, your computer talks to the website's server to exchange information. But sometimes, there can be a sneaky computer server in the middle, just like the clever person with the envelope.

    This sneaky server intercepts the information you send and receive. It can change the information or even pretend to be you. It then sends the altered information to the website. The website responds to this changed information, and the sneaky server sends it back to your computer.

3. What are the 2 spiders available for use in ZAP?

    Traditional Spider: The traditional spider is a tool in ZAP that automatically explores and navigates through a target website, following links and crawling through different pages. It helps in mapping out the website's structure and discovering potential vulnerabilities.

    AJAX Spider: The AJAX Spider, as the name suggests, is specifically designed to handle websites that heavily rely on JavaScript and AJAX technologies. It can crawl and interact with dynamic web pages that change their content without reloading the entire page. The AJAX Spider helps in identifying security issues in modern web applications that extensively use JavaScript and AJAX.

4. What situations are they best suited for?

    Traditional Spider in ZAP is best suited for scanning and mapping traditional websites that primarily use HTML for content rendering. It can effectively crawl through the website's structure, follow links, and discover vulnerabilities in areas such as input validation, session management, or access controls. The Traditional Spider is a good choice for initial reconnaissance and comprehensive testing of standard web applications.

    AJAX Spider in ZAP is specifically designed to handle web applications that heavily rely on JavaScript and AJAX technologies. These applications often have dynamic content that updates without page reloads, making it challenging for traditional spiders to crawl and interact with such pages. The AJAX Spider is capable of executing JavaScript and mimicking user interactions to crawl through AJAX-driven websites. It helps in identifying security issues unique to modern web applications, such as client-side vulnerabilities, API security, or improper handling of JavaScript code.



## Things I reviewed

[Python Tools](https://hackersonlineclub.com/python-tools/)