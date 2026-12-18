# CS-305-Portfolio
CS305 Software Security Portfolio
Gysella Martin

My client for this course was Artemis Financial. They are a consulting company that builds financial plans covering savings, retirement, investments, and 
insurance. Artemis Financial wanted to modernize their web app and keep client data safe during file transfers. They needed a checksum verification step and 
encrypted HTTPS communication so users could send and receive data securely. When reviewing the application I did well by following a step-by-step plan and using 
standard tools instead of guessing. I relied on Java's built-in libraries and OWASP Dependency-Check to spot problems. Coding securely matters because client 
financial records are sensitive and attackers look for weak spots. Strong software security protects customer trust, helps avoid costly breaches, and keeps the 
company's reputation intact. The most challenging part was dealing with outdated plugin settings and certificate warnings. Running OWASP Dependency-Check needed 
an update from version 5.3.0 to 10.0.4 along with an NVD API key and disabling the broken OSS Index analyzer. Fixing the Chrome "Not secure" warning was also 
tricky until I regenerated the self-signed certificate with a localhost Subject Alternative Name (SAN) and trusted server.cer in Windows. The most helpful 
part was following the Vulnerability Assessment Process Flow diagram because it broke a big job into clear steps.

I added multiple layers of security instead of relying on just one fix. First, I generated a 2048-bit RSA keystore (keystore.jks) and exported server.cer with Java 
keytool. Then I configured HTTPS on port 8443 inside application.properties to encrypt network traffic. Next, I added a /hash endpoint in SslServerApplication.java 
using SHA-256 to verify data integrity. In the future I would use automated dependency scans, official CVE advisories, and a structured review checklist to assess 
risks and pick the best fixes. To make sure the app worked and stayed secure I ran SslServerApplication.java in Eclipse and checked for console errors. Then I 
opened https://localhost:8443/hash in Chrome to confirm the developer name, data string, SHA-256 label, and checksum loaded cleanly without a browser warning. 
After refactoring I ran the Maven dependency-check:check build and checked the generated HTML report (dependency-check-report.html). That confirmed the build 
succeeded and my changes did not add new third-party dependencies or vulnerabilities. Helpful references I used were Oracle's Java security and keytool docs, OWASP 
documentation, the SSL Shopper certificate guide, and Iron-Clad Java. Useful habits I will carry into future projects include using proven built-in APIs like 
MessageDigest, keeping SSL settings inside application.properties, carefully checking real flaws versus false positives, and retesting after every change. To future 
employers I would show my completed Artemis Financial Practices for Secure Software Report along with this README.md. The report includes screenshots of my 
generated server.cer certificate, the trusted HTTPS /hash checksum page, clean Eclipse startup output, and the Maven OWASP Dependency-Check scan. Together they show 
hands-on skills in Java, Spring Boot, HTTPS configuration, cryptographic hashing, and basic security testing.
