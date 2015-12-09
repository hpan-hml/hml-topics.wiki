# Overview

Amazon Web Services (AWS) provides a cloud-oriented infrastructure for computing, data storage, and software defined networking (SDN). 

# Availability

## AWS Management Console

## AWS SDK

## AWS CLI

# Services

The AwS _service mix_ may be presented as in categories as represented in the AWS _Management Console_. Servies that may be of particular interest to the initial AWS service application:

* EC2
* EBS
* S3
    * Ed. Note: See _Sample_ projects in [AWS tooling for Eclipse IDE]
* IAM
* RDS
* VPC

**Ed. Note: AWS SDN Domain Model and LAN Domain Model - Theory and Prospective Applications:** Ancillary to this trivial _laundry list_, a manner of a _domain model_ may be developed across the AWS _service mix_, with a _model package_ defined for each individual _service component_ and AWS SDK procedures presented -- insofar as may be possible in a platform-neutral model -- as of individual _classes_, _attribues_, and _operations_ in each respective _package_. Such a _domain model_ may be developed using the Papyrus extensions for the Eclipse IDE, as principally an expression in UML abstract syntax. 

In applications, a _domain model_ for AWS may serve as to provide a manner of normative structure for application components -- for instance, as may be developed in an application of the Eclipse Graphiti tools. Graphiti and Papryus are both projects of the Eclipse Modeling Framework (EMF) project.

Ideally, a normative AWS domain model may be defined as in parallel to a normative LAN domain model, such that each respective domain model may be applied in a context of administrative tooling, if not moreover in a context of diagnostic and support applications, and such that each respective domain model's applications would interoperate consistently.

## Compute Services

* [Elastic Compute Cloud (EC2)][aws.ec2]
    * Ed. Note: EC2 _Spot Instances_ (Concept) - See _Sample_ projects in [AWS tooling for Eclipse IDE]
* [EC2 Container Services (ECS)][aws.ecs]
* [Elastic Beanstalk][aws.elasticbeanstalk]
* [Lambda][aws.lambda]

## Storage and Content Delivery Services

* [Simple Storage Service (S3)][aws.s3]
* [CloudFront][aws.cloudfront]
* [Elastic File System][aws.efs]
* [Glacier][aws.glacier]
* [Snowball Import/Export][aws.importexport]
* [Storage Gateway][aws.storagegateway]

## Database Services

* [Relational Database Service (RDS)][aws.rds]
* [DynamoDB][aws.dynamodb]
* [ElastiCache][aws.elasticache]
* [Redshift][aws.redshift]
* [Database Migration Service][aws.dms]

## Networking Services

* [Virual Private Clout (VPC)][aws.vpc]
* [Direct Connect][aws.directconnect]
* [Route 53][aws.route53]

## Developer Services

* [CodeCommit]
* [CodeDeploy]
* [CodePipeline]

## Management Services

* [CloudWatch]
* [CloudFormation]
    * Ed. Note: See _Sample_ projects in [AWS tooling for Eclipse IDE]
* [CloudTrail]
* [Config]
* [OpsWorks]
* [Service Catalog]
* [Trusted Advisor]


## Identity and Security Services

* [Identity and Access Management (IAM)]
* [Directory Service]
* [Inspector]
* [(WAF)]

## Analytic Services

* [(EMR)]
* [Data Pipeline]
* [Elasticsearch]
* [Kinesis]
    * Ed. Note: See _Sample_ projects in [AWS tooling for Eclipse IDE]

## Internet of Things (IoT) Services

* [AWS IoT]

## Mobile Application Services

* [Mobile Hub]
* [Cognito]
* [Device Farm]
* [Mobile Analytics]
* [Simple Notification Service (SNS)]

## Web Application Services

* [API Gateway]
* [AppStream]
* [CloudSearch]
* [Elastic Transcoder]
* [Simple Email Service (SES)]
    * Ed. Note: See _Sample_ projects in [AWS tooling for Eclipse IDE]
* [(SQS)]
    * Ed. Note: See _Sample_ projects in [AWS tooling for Eclipse IDE]
* [(SWF)]

## Enterprise Application Services

* [WorkSpaces]
* [WorkDocs]
* [WorkMail]