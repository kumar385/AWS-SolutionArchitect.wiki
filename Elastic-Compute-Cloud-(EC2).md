Elastic Compute cloud is a web service that provides secure, resizable compute capacity in the cloud.
You can scale up and down with in minutes.

# Instance Families: eg.
  * High Memory upto 4 TB memory = machine learning
  * Compute optmized 
  * Storage optimized - high bandwidth to fast SSD.
 
## Pricing Model
  * Ondemand: paid for by the second with no commitment
    1. Stop and start as desired
    2. No Commitment
    3. Pay fixed price for use by second
    4. Use cases
       - Application with erratic traffic pattern
       - Transient Execution
          1. Dev test
          2. Short term websites - marketing promotions or weekend or something like.
    5. Very convenient
    6. Low cost and flexible
        
  * Spot - Per second,based on bid, pre emptible.
     1. Spot price vary based on demand.
     2. Instance launched when spot price drops lower the bid price and terminates when spot price goes beyond bid price.
     3. Use cases:
         - Flexible execution times
         - Very cost sensitive applications.   

  * Reserved - provide guarenteed capacity,lower per-second pricing based on upfront time commitment or payment
     1. Sold on one year or 3 year commitment
     2. Use cases:
       - Application with stable traffic pattern
       - Application with stable base traffic with occasional spikes
     3. Provides per second discount - upto 75%

  * Dedicated hosts - Physical server dedicated to your use.Allows you to use software licenses that do not support running in virtualized environment. 
      1. No Other customer can run this.
      2. Use Cases:
         - Regulatory requirement do not allow multi tenant virtualization
         - Software licenses that do not allow license migration
         - Preference for not sharing server for performance 
# Instant types:
https://aws.amazon.com/ec2/instance-types/

# Elastic Block Store (EBS)
Provide persistent block storage volumes attached to EC2 instances. Each EBS is automatically replicated with in its availability zone to protect you from component failure and can be attached to same availability one that is running instance in same availability zone.
## volume types:
Volume is like disk drives. Root volume create at launch time.
### General purpose SSD:
- Balance price and performance.
- typical applications and webservers
- Performance based on volume size
- 3 IOPS per volume GB t0 10k GPS
- minimum 100 IOPS 
- Can burst upto 3K IOPS
### Provisioned IOPS SSD:
- Provides consistent through put
- Use cases: IO intensive workload eg: databases
- Upto 20k IOPS
- Maximum IOPS volume sie of 50:1

### Throughput optimized HDD
- Low cost magnetic storage
- optimized through put instead of IOPS
- Good for sequential read workloads
- Cannot be boot volume

### Cold HDD (SC1)
- Lowest cost magnetic storage
- Optimized for through put rather than IOPS
- Cannot be boot volume
- Designed for infrequent access data. eg: archival storage
### Magnetic standard
- infrequent access data.
- lowest magnetic storage that **can be used as boot volumen**
- optimized for throughput rather than IOPS.
      
# EC2 Instances
# EC2 Security groups 
- like software firewall resident on instance
- Rules control network traffic access
- Default:
  1. All inbound traffic blocked until port open insecurity group
  2. Outbound all ports are open.
  3. Security group can allow traffic, cannot block any ip
- Security groups are stateful
 1. Open inbound port automatically allow outbound ports 
 2. Instance can have multiple security groups
 
  

