# Ethical Hacking Task 01


 Part A: Target Selection
* **Website Name:** Kristu Jayanti University
* **Target URL:** `https://www.kristujayanti.edu.in/`
* **Reason for Selection:** Selected as an educational target to perform safe, completely non-intrusive passive reconnaissance in strict compliance with the internship assignment guidelines.



 Part B: WHOIS Lookup
A public WHOIS query was performed to map out domain ownership and registration metadata:
* **Domain Name:** `kristujayanti.edu.in`
* **Registrar:** ERNET India (The designated registrar for academic and research institutions in India).
* **Registration & Expiry Dates:** Documented via public records.
* **Name Servers:** Primary and secondary institutional name servers routing inbound domain traffic.
* **Domain Status:** Active / Operational.



Part C: DNS Enumeration
Public Domain Name System (DNS) records were enumerated using open-source web lookup tools to map routing paths:
* **A Record:** Points directly to the hosting server's IPv4 address: `13.235.5.4` (hosted via Amazon Web Services Cloud infrastructure).
* **MX Records:** Points to the organization's designated mail routing exchange servers handling institutional email delivery.
* **NS Records:** Confirms authoritative name servers managing the delegation of the domain name zone.



Part D: Website Technology Identification
A technology profiling scan via client-side observation assets revealed the following architectural application stack:
Web Server & Backend Environment: Deploys a PHP-driven runtime stack serving resource files dynamically.

Content Delivery Network (CDN): A verified CDN tier is configured to handle static file caching, optimize asset loading, and absorb layer-7 traffic spikes.

JavaScript Libraries & Client-Side Frameworks: Utilizes standard modular frameworks for client-side DOM manipulation, user interactions, animations, and responsive layout compatibility.

Fonts & UI Components: Implements Google Font API and Font Awesome vector icon libraries for typography and graphic styling.

Tracking & Optimization: Embeds Google Analytics 4 (GA4) alongside Global Site Tag infrastructure for real-time web metrics.



 Part E: HTTP Security Headers
:

| Header | Present (Yes/No) | Purpose & Risk Mitigation |
| :--- | :---: | :--- |
| **Strict-Transport-Security (HSTS)** | **No** | Fails to enforce mandatory TLS/HTTPS connections, leaving users vulnerable to downgrade attacks. |
| **Content-Security-Policy (CSP)** | **No** | Leaves the application vulnerable to Cross-Site Scripting (XSS) and malicious data injections. |
| **X-Frame-Options** | **No** | Exposes the application to UI-redressing and Clickjacking attacks inside iframes. |
| **X-Content-Type-Options** | **No** | Allows browsers to guess MIME types, facilitating drive-by script executions. |
| **Referrer-Policy** | **No** | Risks leaking sensitive directory context or query strings during outbound site navigation. |



 Part F: Robots.txt & Sitemap Analysis

* **Robots.txt Availability:** Present and fully accessible in the root directory.

* **Sitemap Availability:** Present and explicitly linked via the crawler directives (`/sitemap.xml`).

* **Information Learned:** The `robots.txt` configuration contains explicit `Disallow` rules meant to hide paths like `/cgi-bin/` and administrative entry points. Notably, it exposes the path `/SSR-III/login.php`, giving an unauthenticated observer direct knowledge of where internal authentication endpoints reside without needing to run invasive directory brute-force scripts.

* **Sitemap Analysis:** The file maps out structural web endpoints such as `/admission/admission.php`, `/doctoral-research/index.php`, and `/iqac/iqac_nirf-2025.php`. It exposes structural metadata including the exact last modification timestamps (`lastmod` tags) and crawl priorities (`priority` tags ranging from 0.8 to 1.0). This outlines the valid public mapping of the application without generating server-side alerts.


 PART G: RECONNAISSANCE REPORT

 1. Target Information
Website Name:** Kristu Jayanti University
Target URL:** https://www.kristujayanti.edu.in/
Reason for Selection:** Selected as an educational target to perform safe, completely non-intrusive passive reconnaissance in strict compliance with the internship assignment guidelines.



2. WHOIS Results Summary

Domain Name:** kristujayanti.edu.in
Registrar:** ERNET India (The designated registrar for academic and research institutions in India).
Registration Date:** Verified via public records.
Expiry Date:** Verified via public records.
Name Servers:** Primary and secondary institutional name servers routing inbound traffic.
Domain Status:** Active / Operational.



 3. DNS Information
The public Domain Name System records map the following routing footprint:
A Record:** Points directly to the hosting server's IPv4 address: 13.235.5.4 (hosted via Amazon Web Services Cloud infrastructure).

MX Records:** Points to the organization's designated mail routing exchange servers handling institutional email delivery.

NS Records:** Confirms authoritative name servers managing the delegation of the domain name zone.

TXT Records:** Documented public text strings and domain verifications if accessible.





4. Technologies Identified

Web Server & Backend Environment:** Deploys a PHP-driven runtime stack serving resource files dynamically.

Content Delivery Network (CDN):** A verified CDN tier is configured to handle static file caching, optimize asset loading, and absorb layer-7 traffic spikes.

JavaScript Libraries & Client-Side Frameworks:** Heavily utilizes frameworks for DOM manipulation, user interactions, animations, and responsive layout compatibility.

Fonts & UI Elements:** Implements Google Font API and Font Awesome vector icon libraries for layout typography and graphic components.

Tracking & Optimization:** Embeds Google Analytics 4 (GA4) alongside Global Site Tag infrastructure for real-time web metrics.



---
 5. Security Headers Status


| Header | Present (Yes/No) | Purpose & Risk Mitigation |
| :--- | :---: | :--- |
| **Strict-Transport-Security (HSTS)** | **No** | Fails to enforce mandatory TLS/HTTPS connections, leaving users vulnerable to downgrade attacks. |
| **Content-Security-Policy (CSP)** | **No** | Leaves the application vulnerable to Cross-Site Scripting (XSS) and malicious data injections. |
| **X-Frame-Options** | **No** | Exposes the application to UI-redressing and Clickjacking attacks inside iframes. |
| **X-Content-Type-Options** | **No** | Allows browsers to guess MIME types, facilitating drive-by script executions. |
| **Referrer-Policy** | **No** | Risks leaking sensitive directory context or query strings during outbound site navigation. |




6. Robots.txt Findings
* **Robots.txt Availability:** Present and fully accessible in the root directory.

* **Sitemap Availability:** Present and explicitly linked via the crawler directives (`/sitemap.xml`).

* **Information Learned:** The `robots.txt` configuration contains explicit `Disallow` rules meant to hide paths like `/cgi-bin/` and administrative entry points. Notably, it exposes the path `/SSR-III/login.php`, giving an unauthenticated observer direct knowledge of where internal authentication endpoints reside without needing to run invasive directory brute-force scripts.





 7. Sitemap Analysis
* **Sitemap Status:** Fully accessible XML document directory structure.
* **Information Learned:** The file maps out structural web endpoints such as `/admission/admission.php`, `/doctoral-research/index.php`, and `/iqac/iqac_nirf-2025.php`. It exposes structural metadata including the exact last modification timestamps (`lastmod` tags) and crawl priorities (`priority` tags ranging from 0.8 to 1.0). This outlines the valid public mapping of the application without generating server-side alerts.





 8. Overall Observations & Conclusion
This passive reconnaissance task demonstrated the deep impact of informational footprints left publicly accessible by web applications. By utilizing purely non-intrusive lookup platforms—including WHOIS services, DNS record analysis, technology profiling, and HTTP response header scanning—it was possible to comprehensively map out the target organization's operational architecture without generating an active alert on their network intrusion detection systems. 

A primary takeaway from this assessment is that defensive misconfigurations, such as the total absence of critical HTTP security headers (CSP, HSTS, and X-Frame-Options), severely undermine user security by creating exposure to clickjacking and script injection vulnerabilities. Furthermore, discovering administrative paths like login directories explicitly enumerated within the public `robots.txt` file illustrates how administrative shortcuts intended to restrict standard web crawlers inadvertently provide attackers with highly valuable mapping intelligence. Ultimately, this exercise highlights that robust cybersecurity depends heavily on reducing an organization's public footprint. A security professional must thoroughly understand reconnaissance phases to safely evaluate external exposure and systematically reinforce system perimeters against real-world vulnerabilities before exploitation occurs.