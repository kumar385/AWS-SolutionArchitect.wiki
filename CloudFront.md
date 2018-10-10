# CloudFront
A content delivery nerwork (CDN) is a distribution servers that deliver pages and other Web content to a user, based on the geographic locations of the user, the origin of the webpage and content deliver server.

CloudFront delivers your content through a worldwide network of edge locations, when an end user requests content that you're serving with CloudFront, the user is routed to the edge locaiton that provides the lowest latency, so content is delivered with the best possible performance.

* Use case: Placing content nearer users to improve response time
* Terminology: Origin , Distribution, Edge Locations
* Content is strored at Edge Locations, which are different thant AWS Regions/Availability Zones
* CloudFront Origins:
1.  S3, EC2, Classic Load Balancer (ELB), Rout 53, and external servers
2.  supports http/https and RTMP Distributions
3.  Distribution is the CloudFront collection of edge locations

* Edge locations can serve content and receive content
* Object caching time defined by TTL
* Cached objects can be cleared, but incur a charge


# Access controls and BUcket access policies
# Security and Encryption
* Default: Buckets and objects are private, accessible only to account owner
* Access COntrol Lists (ACL)
 1. Offer read/write control to owner, other accounts, public for bucket/object
 2. Coarse-grained
* Bucket Poicies
 1. Finecgraned controls for buckets/objects
 2. E.g. GetObect ACL
* Logging/event notification

## S3 Encryption
### In - Transit:
* SSL/TLS
* Turned on for objects by default

At-rest
* Server-side encryption
1. SSE-S3: S3 Managed Keys - check box implemented, object level keys, master rotation
2. SSE-KMS: Use of AWS Key Management service - Use of envelope to retrieve private key, keys under customer control
3. SSE-C: Customer-managed keys given to S3 to crypt/decrypt objects

* Client-side encryption
1. Encryption/decryption handled at client end,S3 sees only encrypted objects
# S3 Transfer acceleration
* offloads object transfer (in/out) from bucket region location to AWS edge location
* Toggle on/off from Management Console (plus CLI and API)
* Generates approx 2X charge over regular network costs

# Exam tips