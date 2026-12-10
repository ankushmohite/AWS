## WAF.

AWS WAF stands for Web Application Firewall. It protects web applications from common web attacks such as SQL injection, DDoS attacks and unwanted traffic.

We create a Web ACL, rules and IP sets. In IP sets, we specify CIDR blocks to allow or block. We can also create rules to inspect HTTP headers and block unwanted requests.

We check LoadBalancer logs that store in S3 bucket. It provide detail info about which CIDER range we need to block.

1. DDoS Attack?
A DDoS (Distributed Denial of Service) attack happens when an attacker sends a huge number of requests to a website or server from multiple systems at the same time. That causes overloads the server, and users cannot access the website.

2. SQL Injection Attack?
SQL Injection happens when an attacker enters harmful SQL code into a website's input fields to access database information.

Easy way to remember for interviews:
- DDoS: Makes the website down.
- SQL Injection: Tries to hack the database.

