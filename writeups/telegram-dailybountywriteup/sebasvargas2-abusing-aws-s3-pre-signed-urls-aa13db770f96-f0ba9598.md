# Abusing AWS S3 Pre-Signed URLs

- **Source URL:** https://medium.com/@sebasvargas2/abusing-aws-s3-pre-signed-urls-aa13db770f96
- **Fetched from:** https://medium.com/feed/@sebasvargas2
- **Fetched:** 2026-12-18
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15052 (id 15052)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Arbitrary JS execution via Content-Type desync on a private bug bounty program on HackerOne

Hello guys!

Today I want to share an interesting bug that I found on my Bug bounty journey, this vulnerability let me execute JS code on third party participants using the AWS S3 buckets of the company, so lets go

### **1. Understanding tha App**

This application is basically a popular transport and delivery food application, for private porpouses we will call this app redacted.com

I started my bug bounty process as normally, making a full enumeration of domains and subdomains, enumerating the versions and the services provided in the scope

Once I finished my recon process I started manual testing on a partner onboarding workflow, the application requiered users to upload identity docuemnts and profile images. Intercepting the traffic with Burpsuite I let me see that all the upload workflow was going through a single GraphQL endpoint /dap-ingite/graphql

Before continue lets gonna understand how web applications use AWS S3 buckets, basically modern applications frequently charge file uploads directly to cloud storage using AWS S3 Pre-Signed URLs, this alloows clients to push assets straigth to an S3 bucket and not charge heavy information to the backend directly

However, when security validation relies on client supplied parameters during signature generation (Like in this case) this basically turns the S3 bucket on a unrestricted file hosting.

So comming back to the app, the upload workflow had three steps:

1. Application schema enumeration: Making a POST request to the GraphQL endpoint using the partnerSubmission query reutrned the internal application identifier (ownerID) form sections and expected upload files jpg, png

2\. Pre-Signed URL generation: The client invoked preSignedUploadURL, passing the ownerID , target field and desired fileExtension (jpg, png)

3\. Direct S3 Upload: The backend returned a HMAC-SHA256 Signed URL (X-Amz-Signature) pointing directly to a production S3 bucket redacted.s3.ap-southeast-1.amazonaws.com

```
{
  preSignedUploadURL(
    ownerID: "61639**0"
    ownerType: application
    sectionName: "bio_details"
    fieldName: "profile_picture_url"
    fileExtension: ".jpg"
  ) {
    url
    path
  }
}
```
So once I understood how the upload process worked I started looking for common vulnerabilities in this type of scenarios, for example Content-Type manipulation

### 2. Vulnerability: Unsigned Headers And Missing Magic Byte Validation

Analizing the generation of Pre-signed URLs I realize were two critical security gaps:

1. Blind trust in fileExtension: The backend accepted fileExtension: ".jpg" from the GraphQL query and send to the S3 bucket without performing server-side magic-byte validation or image re-enconding
2. Unrestricted Content-Type in X-Amz-SignedHeaders: Inspecting the query parameters of the AWS pre-signed URL showed that X-Amz-SignedHeaders only enforces content-md5;host. Because Content-Type header was not cryptographically bound to the signature, AWS s3 accepted whatever kinf of Content-Type header supplied by the client during the PUT request

Even though the S3 object key ended in .jpg uploading an HTML file with Content-Type: text/html caused the S3 to store and serve the object and active web document with JS ready to execute in whatever to access to that link

curl -s -X PUT "$UPLOAD\_URL" \

-H "Content-Type: text/html" \

--data-binary @payload.html

### 3. Security impact and Business Risk

Allowing untrusted users to upload and serve arbitrary HTML and Javascript direclty from production cloud infrastructres exposes the organization to severe techical and operational risks:

1. **Internal Compromise through Stored XSS against Support Staff**: This was a onboarding partner workflow, once you finish uploading the documents, an Internal reviewer opens or preview the uploaded S3 object in a browser context and the embedded JS executes inside and authenticated employee session exposing internal tooling, partner PII and internal information
2. **Escalating to Account Takeover ATO via Custom origin and misconfigured CORS**: While AWS S3 isolates default bucket origins via the Same-Origin Policy (SOP), production cloud architectures frequently map buckets behind CloudFront distributions or custom subdomains (e.g., assets.redacted.com) or configure permissive CORS policies (Access-Control-Allow-Origin). Under either configuration, arbitrary JavaScript execution on the bucket immediately escalates into full cross-origin session hijacking, token exfiltration, and Account Takeover.
3. **High-Credibility Credential Harvesting & Brand Impersonation:** Attackers can host perfect clones of the company’s authentication and OTP portals directly on legitimate, named AWS infrastructure protected by valid Amazon TLS certificates. Because the links originate from official cloud storage paths associated with the organization, they bypass domain reputation filters, corporate secure email gateways and other controls.
4. **Malware spreading:** By abusing the organization’s trusted S3 bucket as a staging server, threat actors can distribute malicious executables, infostealers, or multi-stage C2 loaders without purchasing or maintaining suspicious external domains.

### 4. Remedation and hardening

Securing S3 upload architectures requires reforcing validation at the cryptographic and storage layers rather than trusting client API inputs:

1. Bind Content-Type in pre-signed URL generation
2. Enforce Content-Disposition: attachment
3. Trigger and AWS lambda function on S3 object events to verify magic bytes and metadata

This vulnerability was reported On HackerOne and was accepted, triaged and resolved under Medium Severity

Thank you for reading!

Stay safe and happy hacking! 🚀
