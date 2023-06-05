### Readings:XSS with w3af, DVWA

[Cross-site scripting](hhttps://portswigger.net/web-security/cross-site-scripting)


1. Explain how a cross-site scripting attack works in non-technical terms.

    A cross-site scripting (XSS) attack is like a hacker sneaking a harmful message into a website. Imagine you're visiting a popular online forum where people can leave comments. Normally, when you read someone's comment, it should be safe and harmless. But in an XSS attack, a hacker manages to inject a malicious script or code into a comment. When you come across that comment and your web browser tries to display it, the harmful script is executed. This script can do things like steal your personal information, redirect you to a fake website, or even take control of your account.

2. What are the three types of XSS attacks?

    Stored XSS: In this type of attack, the malicious script is permanently stored on the target website's server. Whenever a user visits a page that displays the stored script, it is executed in their browser.

    Reflected XSS: In a reflected XSS attack, the malicious script is embedded in a URL or input field. When a user clicks on a specially crafted link or submits a form, the script is reflected back from the server and executed in their browser.

    DOM-based XSS: This type of XSS attack occurs when the malicious script manipulates the Document Object Model (DOM) of a webpage. The script directly modifies the webpage's structure or behavior, leading to unexpected and potentially harmful actions.

3. If an attacker successfully exploits a XSS vulnerability, what malicious actions would they be able to perform?

    Stealing sensitive information: The attacker can capture personal data, such as usernames, passwords, credit card details, or other confidential information, by intercepting the user's input or monitoring their activity on the compromised website.

    Session hijacking: By obtaining the user's session cookies or tokens, the attacker can take control of the victim's session and impersonate them, potentially accessing their accounts and performing actions on their behalf.

    Defacement or content manipulation: The attacker may modify the website's content, replacing legitimate information with malicious or misleading content. This could harm the reputation of the website or deceive users.

    Phishing attacks: XSS vulnerabilities can be used to create convincing phishing pages that trick users into entering their credentials or personal information on a fake website, which the attacker can then collect.

    Drive-by downloads: The attacker can deliver malicious files or software to the victim's computer without their knowledge or consent, potentially leading to further compromise of their system.

4. What are some security controls that can be implemented to prevent XSS attacks?

    Websites should validate and sanitize user input to ensure it doesn't contain harmful scripts. Additionally, any output displayed on the website should be properly encoded to prevent script execution. Implementing a CSP helps restrict the types of content that can be loaded on a website, thereby reducing the risk of XSS attacks. It allows the website to define trusted sources for scripts, stylesheets, and other resources. WAFs can be set up to monitor and filter web traffic, detecting and blocking malicious requests that may contain XSS payload. Keeping web applications and frameworks up to date helps address known security vulnerabilities, reducing the risk of exploitation.

## Things I want to know