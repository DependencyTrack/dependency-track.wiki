Dependency-Track serves as a remote mirror to NIST NVD data. This data is the publicly available vulnerability information that Dependency-Check relies on during analysis.

Dependency-Track can provide standalone Dependency-Check CLI, Ant, Maven or Jenkins installations a mirrored copy of NIST NVD data. A common use case is where firewalls or other security devices prevent build machines from accessing the Internet. It is a good practice to lock down build environments, but in doing so, data feeds like those from the National Vulnerability Database may not be accessible. Dependency-Track solves this issue by providing a mirrored copy of the NIST NVD data feed which Dependency-Check can use instead.

The NIST/NVD data feed can be used by specifying http://HOSTNAME/CONTEXT/nist/FILENAME. For example: http://localhost:8080/dtrack/nist/nvdcve-2.0-2002.xml.gz. The NVD mirror is automatically updated every 24 hours.

##Dependency-Check Mirror Configuration
The exact method for configuring Dependency-Check will vary depending on what Dependency-Check implementation you're using (i.e. Ant, Maven, Jenkins, Command Line). However, regardless of the implementation used, there are four settings that need to be specified.

**CVE 1.2 modified URL:**
http://myserver/dtrack/nist/nvdcve-Modified.xml.gz

**CVE 2.0 modified URL:**
http://myserver/dtrack/nist/nvdcve-2.0-Modified.xml.gz

**CVE 1.2 base URL:**
http://myserver/dtrack/nist/nvdcve-%d.xml.gz

**CVE 2.0 base URL:**
http://myserver/dtrack/nist/nvdcve-2.0-%d.xml.gz