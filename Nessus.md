Access nessus at the following URL using the credentials set at the first run: https://localhost:8834
Two main areas to navigate:
+ Scans: Create, start, and inspect security scans
+ Policies: Create and edit security policies. A policy is a set of security options related to a Nessus vulnerability assessment. 
Creating a new policy:
1. Navigate to the plugins area
2. Select `New Policy`
3. Select `Advanced Scan`
4. Choose name and Description
	+ Credentials Area can be used to add specific creds for a scan
	+ Compliance can be used to examine specific compliance areas
	+ Plugins are allows us to manually enable and disable plugins for Nessus: Only enable the plugins you need
6. Configure the Discovery area
	+ Choose whether to enable/disable ping, other keep as default
7. Configure port scanning area: Enable all three types of scans here (including UDP)
8. Keep Service Scan default unless you want to disabled TLS/SSL scanning
9. In the Brute Force section (Assessment > Brute Force) we can define which wordlists to use and retry settings
10. Everything else should be fine to keep default
After configuring the policy go to the `Scans` section then hit `New Scan`
Afterwards we can select the user defined policy you created earlier. 
Then, we can configure the:
+ Name
+ Description
+ Output folder
+ Targets