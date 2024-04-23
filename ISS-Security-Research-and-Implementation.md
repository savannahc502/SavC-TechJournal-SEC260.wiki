# Introduction
These two labs required research into four security controls that could be implmented into ISS, and then actually implmenting them on our systems. 

***
# Research
Four URLS that discuss how to secure the IIS web server:
1. https://docs.delinea.com/online-help/secret-server/security-hardening/securing-iis-server/index.htm
2. https://www.upguard.com/blog/10-steps-for-improving-iis-security
3. https://blog.netwrix.com/2022/10/21/enable-windows-authentication-iis/
4. https://www.calcomsoftware.com/iis-10-hardening-6-configurations-changes-to-harden-iis-10-web-server
5. https://www.xsofthost.com/help/setup-dynamic-ip-address-restrictions-anti-ddos-attack-iis8/

Four security controls that I will implement into my IIS web server in the next class lab:
1. Prevent non HTTPS Connections: HTTPS uses SSL, which is much more secure than other protocols like HTTP. Users need to be redirected to HTTPS if they attempt to access any non-SSL resource.
2. Restrict User Access: Make sure users only have read access (perhaps even disabling anonymous authentication, will check with professor about this)
3. Dynamic IP Restrictions Module: Enable and configure this module so that IP addresses are temporarily blocked if they make an high number of concurrent requests or make a large number of requests over small per-defined period of time.
4. Relocate and secure IIS log files: Attackers may attempt to locate the default IIS log file location and scrub evidence of their activities, so moving the location that the log files are stored on away from the directory where web applications are being stored. 

***
# Implementation