This is not very important for exam, might be one question.

# AWS Storage gateway:
Hybrid storage service that enables your on-premises applications to seamlessly use AWS cloud storage.
you can use the service for backup and archiving, disaster recovery.

Storage gateway integrates with GLacier and lifecycle Management

## Options:
### File Gateway
* Flat files stored in S3
![](https://docs.aws.amazon.com/storagegateway/latest/userguide/images/file-gateway-concepts-diagram.png)

### Volume Gateway


* Stored volumes: Volumes help on-prem and backed up to S3

Stored volumes let you store your primary data locally, while asynchronously backing up that data to AWS. Stored volumes provide your on-premises applciations with low-latency access to their datasets, while providing durable, off-site backups. You can create storage volumes and mount them as iSCSI devices from your on-premises application servers. Data written to your stored volumes is stored on your on-premises storage hardware. This data is asynchronously backed up to Amazon S3 in the form of Amazon Elastic Block Store snapshots.

![](https://docs.aws.amazon.com/storagegateway/latest/userguide/images/aws-storage-gateway-stored-diagram.png)

**key factors**
- Volume storage
- Primary storage local, attached to Storage Gateway
- Backs volumes up to S3 via EBS snapshots
- Volumes can be recovered and retrieved


* Cached Volumes: Volumes held in S3 and frequently accessed volumes held on-prem

Cached volumes let you use Amazon S3 as your primary data storage while retaining frequently accessed data locally in your storage gateway. Cached volumes minimize the need to scale your on-premises storage infrastructure, while still providing your applications with low-latency access to their frequently access data. you can create storage volumes up to 32 TB in size and attach to them as iSCSI devices from your on-premises application servers. Your gateway stores data that you write to these volumes in Amazon S3 and retains recently read data in you on-premises storage gateway's cache and upload buffer storage.

![](https://docs.aws.amazon.com/storagegateway/latest/userguide/images/aws-storage-gateway-cached-diagram.png)

1. Volume storage
2. Primary storage is S3
3. Accessed volumes recovered and retrieved from S3 and placed in local cache
4. Used for AWS commitment and to reduce local storage needs.



### Gateway Virtual Tape Library(VTL)
Tape gateway offers a durable, cost-effective solution to archive your data in the AWS Cloud. The VTL interface it provides lets you leverage your existing tape-based backup application infrastructure to store data on virtual tape cartridges that you create on your tape gateway. Each tape gateway is preconfigured with a media changer and tape drives, which are available to your existing client backup applications as iSCSI devices. You add tape cartriges as you need to archive your data.

![](https://docs.aws.amazon.com/storagegateway/latest/userguide/images/Gateway-VTL-Architecture2-diagram.png)

- Used for archive backup
- Supports popular backup applications from NetBackup,Veeam,etc

**Key factors:**

- Tape storage
- Uses virtual media changer and virtual tape drives
- Backup applications interact with media changer and tape drives to create virtual tapes
- Virtual tapes stored in S3
- Integrates with Lifecycle Management



# Snowball : dedicated appliance



# Snowmobile: Truck