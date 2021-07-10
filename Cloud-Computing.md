## Characteristics
* _Rapid Elasticity_ - Increase/Decrease resources based on demand(cpu utilization) - scaling out/in
* _On-Demand self-service_ - create services/resources whenever needed 
* _Provider-pooled computing resources_ sharing resources with physical server, multi-tenancy, virtualization
* _Metered service usage_ - pay as you go, no rental
* _Broad network access_ - Any network, Any time , Any location through Internet/web enabled device


## Deployment models
* Public - AWS, GCP, Azure
* Private - cloud operated by single organization (maintained by org or 3P)
* Hybrid - Public + Private

## Service models
* IAAS - Infrastructure as a Service 
> provides networking, computers, data storage space and other resources such as virtual-machines, block or file-based storage, load balancers, IP addresses, virtual networks
> highest level of flexibility
eg: EC2(AWS), Google Compute Engine(GCP), Azure, Rackspace, Digital Ocean, Linode
* PAAS - Platform as a Service
> removes the need to manage underlying infrastructure
> helps focus on deployment and management of application
> provides you computing platforms which typically includes operating system, programming language execution environment, database, web server
eg: Elastic BeanStalk(AWS), Heroku, Google App Engine(GCP), Windows Azure (Microsoft)
* SAAS - Software as a Service
> completed product run and managed by service provider
> Provides on-demand software and there is no need to worry about installation and setup of the application
eg: Rekognition on ML (AWS), Gmail, Dropbox, Zoom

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
