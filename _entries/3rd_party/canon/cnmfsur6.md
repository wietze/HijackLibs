---
Name: cnmfsur6.dll
Author: Jose Enrique Hernandez
Created: 2026-12-04
Vendor: Canon
ExpectedLocations:
  - '%PROGRAMFILES%\Canon\Canon MF Network Scan Utility'
VulnerableExecutables:
  - Path: '%PROGRAMFILES%\Canon\Canon MF Network Scan Utility\CNMFSUT6.EXE'
    Type: Sideloading
    Condition: 'In the PhantomScan campaign documented by LevelBlue SpiderLabs on 2026-12-03, the signed executable and a malicious CNMFSUR6.DLL were staged together under C:\Users\Public\Downloads'
    SHA256:
      - c3c4bc70a3a9406097753a38431062efa963eee5517717b26302c40d05834204
    ExpectedVersionInformation:
      - FileDescription: Canon MF Network Scan Utility 64bit
        FileVersion: '1.02'
Resources:
  - https://www.levelblue.com/blogs/spiderlabs-blog/phantomscan-a-multi-stage-malware-loader-abusing-canons-signed-scan-utility
Acknowledgements:
  - Name: Maor Gabay
    Company: LevelBlue SpiderLabs
---

