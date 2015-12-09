# Overview

Amazon Web Services (AWS) provides a cloud-oriented infrastructure for computing, data storage, and software defined networking (SDN). 

In a functional manner, the set of services provided by AWS -- i.e. the AWS _service mix_ -- may be described as in a sense of individual _service components_, referencing the effective AWS _service architecture_ as defined originally of Amazon Web Services. 

**Ed. Note: Concept, _AWS Application_.** AWS _service components_ may be applied by _AWS application_ developers, as to provide any effective set of _application-layer services_ -- such as, in a basic sense, to provide an essential _service mix_ for virtual private hosting (VPS) services, such as may include a conventional UNIX remote shell service, Internet email service, and file storage services. A functional subset of AWS _baseline service components_ is defined, below, such that  may be applied to such effect -- essentially, as to emulate a conventional VPS service, though emulating such service in an application of a basic _service mix_ as provided by Amazon Web Services, juxtaposed to any manner of conventional VPS hosting arrangement. 

In applications of  AWS _service components, any number of more complex combinations may be defined -- as in applications of AWS _baseline service components_ and _application-layer AWS services_ -- such as may be applied in providing a  _mobile app_ or _web app_ service.

AWS provides, in effect, a component-oriented model for _service management_ and _service applications_. This article will make reference primarily to the _service management_ features of AWS, leaving any designs for _service applications_ as a prospective exercise to the reader. 


# Availability

## AWS Management Console

## AWS SDK

## AWS CLI

# Services

The AwS _service mix_ may be presented as in categories as represented in the AWS _Management Console_. 

Services that may be of a particular interest to the initial AWS service application developer may include:

* Individual and group-oriented administrative credentials and permissions for accessing AWS services, as 'root' or other user: IAM
* Instances of _Compute_ Services: EC2
* Data Storage: EBS, S3
    * Ed. Note: See _Sample_ projects in [AWS tooling for Eclipse IDE]
* Database services: RDS (Conventional DBMS), DynamoDB (NoSQL)
    * Ed. Note: See also - OpenStack _Swift_ services ([Swift - Open Stack Wiki](https://wiki.openstack.org/wiki/Swift))
* Software Defined Networking - Subnetting, IP addressing, and Routing in a context of AWS service components: VPC

Other AWS service components may serve to provide ancillary support for defining application-layer functionality, in AWS applications.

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