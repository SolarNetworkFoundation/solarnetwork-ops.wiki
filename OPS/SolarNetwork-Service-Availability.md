This document describes how SolarNetwork Foundation (SNF) manages the availability of the
SolarNetwork platform at a high level, from system design to backup/restore procedures.

Here is a high-level diagram of the SolarNetwork infrastructure:

<img title="SolarNetwork infrastructure diagram" src="images/ops/solarnetwork-infrastructure-2023-02.svg">

# Main applications

The main SolarNetwork applications are:

 * **SolarIn** - for collecting data from nodes, and providing instructions to them
 * **SolarJobs** - for running batch jobs like data export and data aggregation and maintenance
 * **SolarQuery** - provides the API for querying collected node data
 * **SolarSSH** - provides remote access to SolarNode devices
 * **SolarUser** - provides a web UI and API for managing SolarNet user accounts
 
All of these applications are deployed as horizontally-scalable Docker container images, hosted on
[AWS ECS](https://aws.amazon.com/ecs/). ECS automatically monitors and adds or restarts instances as
needed.

All the code for these applications is open source and [stored in
GitHub](https://github.com/SolarNetwork/solarnetwork-central/).


# Application configuration

All application configuration is stored in GitHub. Non-sensitive configuration information is stored
publicly within this repository. Sensitive configuration information, such as system passwords,
are stored in a private GitHub repository and encrypted using [git-secret](https://git-secret.io/).


# User Data

**User Data** in SolarNetwork refers to all data collected and stored in the SolarNetwork platform:

 * Account information for registered users
 * Account service configurations, such as Data Import, Data Export, Data Expiration, OCPP, OSCP
 * Metrics collected from SolarNode devices, known as "datum streams"
 
## Network transport encryption

All SolarNetwork applications require network transport-level encryption for public-facing services.
There are two main transport encryption schemes used:

 * TLS encryption for all hosted applications, web APIs, and data channels such as MQTT
 * SSH encryption for SolarSSH
 
All SolarNetwork APIs make use of the [HMAC+SHA256](https://github.com/SolarNetwork/solarnetwork/wiki/SolarNet-API-authentication-scheme-V2)
cryptographic scheme to verify both the data integrity and authenticity of all requests.

The SolarIn application additionally uses X.509 client certificates for authentication of SolarNode
devices.

## Data replication

All user data is stored first in a primary database system hosted on [AWS
EC2](https://aws.amazon.com/ec2/), persisted on various encrypted [EBS](https://aws.amazon.com/ebs/)
filesystems. The primary database is replicated in real-time to one or more replica database systems
also hosted on AWS, persisted on other encrypted EBS filesystems. All filesystems provide
block-level checksums for data integrity validation.

## Data archiving

Additionally the primary database is archived in near-real-time to [AWS
S3](https://aws.amazon.com/s3/) for disaster recovery purposes. By "near-real-time" we mean each
database journal "page" is copied to S3 after it reaches its size limit, which is currently 16MB.

Additionally the primary database has "snapshots" created and the snapshot is archived to S3 for
disaster recovery purposes. These snapshots reduce the amount of time required to fully recover a
failed database system. The following snapshots are maintained:

 * full backups monthly
 * differential backups weekly (everything since the last full or differential backup)
 * incremental backups daily (everything since the last full, differential, or incremental backup) 

## Disaster recovery

In the event of a total loss of the primary EBS filesystems hosting the primary database system,
one of the real-time replica database systems can be re-configured as the primary and take over
responsibility.

In the event of a total loss of both the primary and all replica EBS filesystems hosting all
database systems, a new primary database instance can be created with new EBS filesystems, and then
restored from the archived data on S3:

 * launch a new database server instance in EC2 using the SNF DB AMI with new EBS filesystems
 * run the backup restore process to restore the database from S3's latest archive data
 
The restore process will use the most recently available snapshot(s), followed by any additional
journal pages to bring the database system as up-to-date as the most recently archived page file.

SNF tests this full-restore procedure at least **annually**.
