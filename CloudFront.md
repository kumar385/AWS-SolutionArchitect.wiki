# CloudFront
A content delivery nerwork (CDN) is a distribution servers that deliver pages and other Web content to a user, based on the geographic locations of the user, the origin of the webpage and content deliver server.

CloudFront delivers your content through a worldwide network of edge locations, when an end user requests content that you're serving with CloudFront, the user is routed to the edge locaiton that provides the lowest latency, so content is delivered with the best possible performance.

* Use case: Placing content nearer users to improve response time
* Terminology: Origin , Distribution, Edge Locations
* Content is strored at Edge Locations, which are different thant AWS Regions/Availability Zones
* CloudFront Origins:
***  S3, EC2, Classic Load Balancer (ELB), Rout 53, and external servers
***  supports http/https and RTMP Distributions
***  Distribution is the CloudFront collection of edge locations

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
# Object versioning
# Object replication
# Object lifecycle management
# Object transfer acceleration
# Exam tips