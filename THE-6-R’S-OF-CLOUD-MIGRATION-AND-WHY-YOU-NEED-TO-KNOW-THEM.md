**https://txture.io/en/blog/6-Rs-cloud-migration-strategies

**Rehosting** - The virtual machine and the application that runs in are simply copied as-is to a cloud provider.

**Example**

A VM currently running on your local ESX cluster is copied to your vSphere instance running on AWS or is 
started as an equivalent AWS EC2 instance, GCP VM instance or a compute instance of some other cloud provider.

**Replatform** - In contrast to rehosting, replatform leads to cloud optimization due to cloud platform adoption.
Replatform is used when backend database of on prem is to be replaced with Cloud PAAS DB.

**Example**

An application currently runs on a VM and uses a NoSQL database running on a different VM. When re-platforming 
to e.g. AWS, AWS DynamoDB may constitute a proper replacement for your on-premises database. 

**Rearchitect** - For highly critical applications that require cloud-native characteristics or applications 
that need thorough modernization due to outdatedness or performance issues a higher migration effort is 
typically profitable and hence should be part of cloud considerations[4]. 

**Example**

You target a cloud solution for your inhouse developed “Production Planning Manager”. Your application is hosted 
on your physical server. As this application provides some of your crucial business capabilities you commission 
the development of a new version of the application based on a cloud-native architecture. During the development 
of your solution blueprint you identify e.g. common data domains, shared service functions as well as expected 
capacity and load demands. Accordingly, you implement a microservice landscape and service façade (typically 
a proper web-based GUI) which you can pack into containers and deploy in a Kubernetes cluster.

**Retire** - The Retire strategy means that an application is explicitly phased out. (Decommissioning)

**Retain** - Retain (or Revisit) means that you do not migrate the application at this point as the app maintain
secret information which does not fix cloud migration at this point.

**Example**

The application in scope involves secret information to be stored and hence the use of filesystem encryption, 
demanding the sole control of yours. It is unlikely (still not impossible) that a public cloud data center 
is the right candidate for your application. This is why you decide to keep the application as-is for now or for longer.

**Repurchasing **- Repurchasing (also called Replacing) is the strategy where the legacy 
application is fully replaced by a SaaS-solution that provides the same or similar capabilities.

**Example**

A typical example of Repurchasing is replacing the outdated on-premise CRM software with a SaaS-solution 
like SalesForce or HubSpot.
