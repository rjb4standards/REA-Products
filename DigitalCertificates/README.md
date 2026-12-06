This folder contains the public certificate (.cer) files used to verify digital objects as *TRUSTED*, i.e. software apps, signed by Business Cyber Guardian.
https://businesscyberguardian.com/

This shows how to check if a digital certificate is listed in a PTI Trust Registry (*TRUSTED*):

- Download Verifyscript.txt and save as a powershell script with the name sagverify.ps1

- Execute the sagverify.ps1 script using the LOC parameter to locate and download the X.509 public key certificate file and -OFile parameter to name output file:

- Run this in a command line window on Microsfot Windows;
    - powershell -c "& { ./sagverify.ps1 -Loc 'https://github.com/rjb4standards/REA-Products/raw/refs/heads/master/DigitalCertificates/BCG-SIGNING-KEY-2030.cer' -OFile test.fil}"

- *View the results showing a trusted object label*

- You can also verify that a PQC compliant public key (ML-DSA-65) is registered as trusted and verifiable using this command:

powershell -c "& { ./sagverify.ps1 -Loc 'https://github.com/rjb4standards/REA-Products/raw/refs/heads/master/DigitalCertificates/mldsa65-public.pem' -OFile PQCtest.fil}"

-  *NOTE: Placeholder to SCITT Receipt URL that resolves a SCITT registration receipt stored on the Microsoft SCITT Transparency Log (Merkle Tree), showing inclusion path on the tree*. [See RFC 9943 for details](https://www.rfc-editor.org/info/rfc9943/)

A SAGScore return value of -1 indicates there are no trust declarations for the object in SAG-CTR Trust Registry identified by this SHA256 hash (Digital DNA ID) value- meaning it's not trusted.

Here is how to check a certificate that is *NOT trusted* (SAGScore: -1)


powershell -c "& { ./sagverify.ps1 -Loc 'https://github.com/rjb4standards/REA-Products/raw/refs/heads/master/DigitalCertificates/Cruell-De-Vil-Pubkey.cer' -OFile test.fil}"


__How do I register a X.509 digital certificate in the SAG-CTR Trust Registry and the Microsoft SCITT Ledger?__


Run sag-pm on the digital certificate (cer) file you wish to register as trusted and submit evidence data to SAG-CTR when asked to submit a trust declaration answer Y

The SAG-CTR Gatekeeper will evaluate the submitted evidence in the Trust Declarations Queue against SAG-CTR Label Owner Registration Policies (see SCITT spec for Registration Policy details) and, **if all checks pass**, the information will be registered in SAG-CTR Trust Registry and Microsoft SCITT Ledger. Here is the SCITT Signed Statement Payload to register a digital certificate TrustDeclaration in the SCITT Merkle Tree Ledger:
```JSON
{
  "Metadata": {
    "subjectType": "https://softwareassuranceguardian.com/object-type/PUBCERT",
    "subject": "ztdnaid: AEB689F8F4FAFC1AB435EA89FBE57315F5AD4D2AF0902EBFB30D566CCBA05FB5",
    "RegPolicy": "ztdnaid: 1F9D89436A6C7E1B7D9A3F29B18A40C9C03D784B58A90E6F8A2B7D4E9F6C1234",
    "statementType": "https://softwareassuranceguardian.com/statement-type/vnd.BCG.TrustDeclaration",
    "statementVersion": "1.0"
  },
  "Statement": {
    "ObjectDNAID": "AEB689F8F4FAFC1AB435EA89FBE57315F5AD4D2AF0902EBFB30D566CCBA05FB5",
    "EvidenceFileHash": "5c0a3524e46ef74b1b9c37aa485e76e3bc3cfa03a2d625500ab1386ecd534753",
    "EvidenceFileName": "2026-06-04_00_00_11_700505_ONLINE_c951e105-dd77-4cba-b469-8f73c29320bc_BCGSIGNINGKEY2030cer_5938862e737ae3ac4819d9e89c321f52.txt",
    "TrustLabelURL": "https://softwareassuranceguardian.com/labellink/getTrustedProductLabel?ProductID=AEB689F8F4FAFC1AB435EA89FBE57315F5AD4D2AF0902EBFB30D566CCBA05FB5&html=1"
  }
}
```

Parties can perform a Trust Registry lookup to view details of this digital certificate stored in the Trust Registry. A SCITT Receipt returns the registered payload along with an inclusion proof showing its location in the Merkle Tree Ledger.

https://softwareassuranceguardian.com/labellink/getTrustedProductLabel?ProductID=AEB689F8F4FAFC1AB435EA89FBE57315F5AD4D2AF0902EBFB30D566CCBA05FB5&html=1 
