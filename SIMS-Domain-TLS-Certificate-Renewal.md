## SIMS TLS Certificate Renewal Process 
Below are the instructions for renewal of the SIMS TLS certificate, which expires annually and must be rotated. The TLS certificate can be renewed within one month from expiry, at which point the process should be initiated due to processing times. 

1. Request a certificate renewal from the ministry service desk. Your supervisor will need to approve the request through the service request system. 
2. After processing the request, you will be required to submit a Certificate Signing Request (CSR) to OCIO0. You can generate one on the command line using OpenSSL, with the following parameters: 

`Country: CA; State: British Columbia; Locality: Victoria; Organization: Government of the Province of British Columbia; Common Name: *sims.studentaidbc.ca
Encryption: RSA:2048`

```
$ openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out sims.studentaidbc.ca.key
$ openssl req -new -key sims.studentaidbc.ca.key -out sims.studentaidbc.ca.csr -subj "/C=CA/ST=British Columbia/L=Victoria/O=Government of the Province of British Columbia/CN=*.sims.studentaidbc.ca" -addext "subjectAltName=DNS:*.sims.studentaidbc.ca"
```

3. Store the private key securely and submit the CSR. 
4. OCIO will be provide a certificate and TLS chain (and potentially other intermediary certificates - TLSRoot, TrustedRoot). You should only need the TLS chain and certificate file. 
5. Test the certificate by installing on a single DEV route in OpenShift. You can paste the values directly into the YAML and save. 
Certificate = sims.studentaidbc.ca.txt
Private Key = [private key that you generated for CSR]
CA_Certificate = TLSChain.txt
6. If successful, the route will display "Accepted"

![image](https://github.com/user-attachments/assets/6ea44da5-c0dc-4f9a-8747-126a8398fcbb)

7. Once you are satisfied with testing, you can now update the GitHub Repository secrets (not environments). Note - you will need to format the certificates/key to have no line breaks. 

![image](https://github.com/user-attachments/assets/34da323f-1a29-42ba-ba25-b289bd7508be)

8. Run the Deploy-All workflow to DEV.  Deployment to other environments will occur through regular stages in upcoming releases. 

9. Run the Deploy form server workflow to DEV. Deployment to other environments will occur through regular stages in upcoming releases. 
 
10. Verify that the certificate has been updated by checking the certificate in the browser and with SSL checker linked below. 

https://www.sslshopper.com/ssl-checker.html 

10. Store Certificates in the secure folder. 
