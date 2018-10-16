# S3 : Simple Storage Service
S3 is object storage built to store and retrieve any amount of data from anywhere. It is designed to deliver 11 9's durability.

## S3 Facts: 
* One of the oldest AWS services
* Incredibly widely used
* Filing cabinet of the internet

## S3 Object:
* Object is a file
* Arbitrary collection of bytes
* S3 i key-value store
* Subresources
 -- Access Control Lists

## S3 Fundamentals:
* Object-based storage
* Durability through data being spread across devices and facilities
* File size from 0 to 5TB 
* Unlimited storage per account
* Files are stored in buckets
* S3 has flat (universal) namespace - bucket names must be unique across all AWS accounts
* Accessible via URL:
 -- https://s3-<region>.amazonaws.com/<bucketname>
 -- Successful file upload returns HTTP 200 code
  
## S3 Data Consistency
* Object copies are placed across a number of devices and facilities for durability
* Object consistency therefore important
* Read after write consistency for new object PUT
* Eventual consistency for overwrite object PUT and DELETE - propogation time for change

## S3 Characteristics
* S3 designed for 99.99% availability
* AWS guarantees 99.9% availability
* AWS guarantees 99.999999999% durability
* Tiered storage avaiable
* Object automated lifecycle management offered
* Supports object versioning
* Support object encryption
* Security via Access Control Lists and Bucket Policies

## S3 Storage Tiers/Classes
* Standard: 99.99% availability , 11 9's durability, Minimum Storage Duration: N/A
* Infrequent Access (IA): Data that is accessed less frequently, but required fast access when needed. Lower fee than standard, but a retrieval fee is chanrged. 99.99% availability and 11 9's durability. Minimum object size: 128 KB*, Minimum storage Duration: 30 days
* Reduced Redundancy: Provides 99.99% availability and 99.99% durability. Lower fee than Standard
* Glacier: Archival storage with very infrequent acces. Varying time for retrieval,but much longer than S3. Minimum object size: N/A, minimum storage duration: 90 days,Durability : 11 9's, Availability: N/A

## Glacier Description:
 Secure,durable and etremely low-cost cloud storage service for data archiving and long-term backup.
 * Standard: 3-5 hours
 * Expedited: 1-5 minutes
 * Bulk : 5-12 hours
 
 ## S3 Transfer Acceleration:
 Enables fast,easy and secure transfer of files over long distance between your client and an S3 bucket, Transfer Acceleration takes advantage of Amazon Cloud Front's globally distributed edge locations. As the data arrives at an edge location, data is routed to Amazon S3 over an optimized network path.

There is OneZone -IA a well - know about it

AWS S3 encryption: you can use your own key if you use API.
## S3 Cross Region Replication
*By default existing objects before replication enabled wont be copied
* Deleting individual object version or delete markers are not replicated
* Delete markers are replicated
*Replication use case: protection and availability of objects
* Region must be unique
* New objects in replicated bucket are copied automatically
* Existing objects in replicated bucket are not copied
* Delete of Delete markers and deleted version wont flow across replicated region

# S3 Lifecycle Management
* Objects often have a predictable use pattern: heavy, infrequent,rarely,never
*Lifecycle managment aligns use patterns to S3/Glacier service offerings
* Automates service offering transitions
* Reduces cost of object storage
* No charge for lifecycle Management

## Lifecycle management aligns object use patterns to S3/GLacier service offerings
* Supports versionaing - both current and previous object versions
* S3 Standard -> S3 IA ->Glacier ->Expiration = none of the stages are mandatory

