## Characteristics
* _Rapid Elasticity_ - Increase/Decrease resources based on demand(cpu utilization) - scaling out/in
* _On-Demand self-service_ - create services/resources whenever needed 
* _Provider-pooled computing resources_ sharing resources with physical server, multi-tenancy, virtualization
* _Metered service usage_ - pay as you go, no rental
* _Broad network access_ - Any network, Any time , Any location through Internet/web enabled device


## Deployment models
* Public 
> Public cloud is a cloud environment owned by a third-party cloud provider that enables availability of resources such as applications, virtual machines, etc., to the general public over the internet.
> A public cloud being a fully virtualized environment provides services in a multi-tenant fashion. Each tenant's data remains separated from other's data.
> Success of a public cloud relies on a high bandwidth network connectivity enabling faster data transmission
> _eg: AWS, GCP, Azure_
* Private
> Private cloud is also recognized as an internal cloud or corporate cloud.
> Usually built and owned within an organization and is a secured cloud-based environment accessible only for the organization.
> In a private cloud:
> Administration can be done either by an internal or by an outsourced staff.
> Same organization technically plays both the roles of cloud consumer and cloud provider.
> Private cloud is most ideal for the organizations which require direct control over the environments to meet security and business compliance requirements.
> **Benefits** 
> * _Higher Security and Privacy_: Achieved using access restrictions to connections made to resources.
> * _Legal Compliance_: Can be deployed in accordance with any retention and access-control policies.
> * _Better Control_: Since private cloud can be accessed only by a single organization, that organization will configure and manage it based on their needs
* Hybrid
> Hybrid cloud environment is the combination of both private and public clouds.
> Organizations use a Hybrid cloud to deploy private clouds for critical workloads and a public cloud to host less critical (or less sensitive) workloads.
> An e-commerce website could be an ideal example. It can be hosted within a private cloud for better security, while its brochure site can be hosted within a public cloud for cost-effectiveness.
> Pre-requisites_
> * Availability of a Public IaaS platform (such as AWS, Microsoft Azure)._
> * Availability of a private cloud ( on-premises or through a private cloud provider)._
> * Ensure adequate WAN (wide area network) connectivity between the two cloud environments._
* Community
> A community cloud is a multi-tenant platform allowing several groups with the same purpose to work on a single platform.
> Similar to a public cloud but with access restricted to a limited set of people.
> Owned jointly by the community members or by a third-party cloud provider.
> The community members typically own the responsibility for defining and evolving the cloud environment.
> _Suitable for joint ventures, research organizations._
## Service models
* IAAS - Infrastructure as a Service 
> provides networking, computers, data storage space and other resources such as virtual-machines, block or file-based storage, load balancers, IP addresses, virtual networks
> highest level of flexibility
_> eg: EC2(AWS), Google Compute Engine(GCP), Azure, Rackspace, Digital Ocean, Linode_
* PAAS - Platform as a Service
> removes the need to manage underlying infrastructure
> helps focus on deployment and management of application
> provides you computing platforms which typically includes operating system, programming language execution environment, database, web server
_> eg: Elastic BeanStalk(AWS), Heroku, Google App Engine(GCP), Windows Azure (Microsoft)_
* SAAS - Software as a Service
> completed product run and managed by service provider
> Provides on-demand software and there is no need to worry about installation and setup of the application
_> eg: Rekognition on ML (AWS), Gmail, Dropbox, Zoom_
* IDaaS - Identity as a service
> is a SaaS-based identity and access management offering.
> is the authentication infrastructure that is hosted and managed by a third-party service provider.
> Types of identities available are:
> _Internal Users_: Internal users are part of an organization such as employees and maintenance personnel.
> _External Users_: External users are those who are using the product or service implemented by an organization such as business partners.
> _Consumers_: Users who use authentication mechanisms to utilize the application such as Facebook.
> Core aspects of IDaaS:
> Identity Governance and Administration (IGA): Provision cloud users and enable password reset functionality.
> Access: User authentication, SSO, and such authorization based integration.
> Intelligence: Identity access log monitoring and reporting.
> Multi-factor authentication is one such type of application such as GitHub where users need to submit multiple factors to access the data.
* DaaS - Data as a Service
> It refers to the fact that data stored in the cloud is available over the network remotely on demand, anytime of day using any type of device where data is stored on cloud service provider infrastructure.
> The data can be included of anything such as files, entire databases, photographs, videos, website data. So it's quite ambiguous and generic in that way. Geographic location is irrelevant because when it comes to storing data in the cloud, cloud providers have the option of replicating data between their data centers around the globe, thus making the data that the user needs locally available.
_> eg: Google Drive, Microsoft OneDrive, Flickr_
* BPaaS - Business Process as a Service
> is anything required for the business to function, although it may not be related to the nature of the business. For example of a business process might include payment card processing, if you want your customers to be able to purchase our goods of services with the debit card or credit card, that payment has to be processed somewhere somehow. So you might outsource that and have it run in the cloud.
* CaaS - Communication as a Service
> involves anything like phones, emails, messaging, video conferencing which are outsourced, handled and also responsible by cloud provider.
_> eg: VOIP,Instant Messaging_

![](https://dachou.github.io/assets/20110326-cloudmodels.png)
[More on Service Models](https://dachou.github.io/2018/09/28/cloud-service-models.html)

## Cloud Components
* Frontend - Mobile, Thin Client( computer without internal hard drive), Thick (typical computer)
* Backend - DataCenter (Collection of servers), Distributed Servers(Spread across locations), Storage, Security

## Key Factors
* Cloud DataCenters
* Virtualization
* Cloud APIs
* Cloud Storage

# Scaling
*  _Vertical Scaling_ - Increase computing power(memory/cpu) on the same server
*  _Horizontal Scaling_ - Provisioning new servers in the load set


# Pros
* Scalability - easy
* Storage - less space
* Data security - better security 
* DR - robust & fast and easy recovery 
* Maintenance - less
* Pay as you GO - payments
* Compute - pay for compute time 
* Storage - pay for data stored in cloud
* Network - Data transfer OUT of cloud. Data transfer IN is free
* 24*7 availability and accessibility
