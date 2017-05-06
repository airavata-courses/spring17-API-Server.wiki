![Apache Airavata](http://airavata.apache.org/assets/img/airavata-brand.png)
 
# Apache Airavata

## **Welcome to the spring17-API-Server wiki!**

A mock thrift service to mimic the behaviour of api-gateway in Apache Airavata, this repository purpose is to solve some of the actual issue's effecting the airavata's development. For more information on the problem descriptions please refer : [Airavata Courses](http://courses.airavata.org/).

### Problem Statement: API Gateway Load Balancing

Our first task is to improve upon the load balancing capabilities of Apache Airavata, API gateway is a part of Airavata's middleware service, providing the essential abstraction and security needed to several micro-services deployed as Component programming interfaces. API gateway is deployed on a single instance in production, hence is the single point of failure for the whole middleware service, therefore this repository will serve as the test bench for trying out all the load balancing and infrastructural technologies and come up with a feasible solution for Airavata.Along with load-balancing, this preoject also serves the infrastructural needs associated with the solution. Please refer [Airavata Docs](http://airavata.apache.org/learning.html) for more details about the architecture.

### Possible solutions:

There are two main areas of work here:

1. **Software Defined Environment:** This part addresses the infrastructural needs for deploying the API-Gateway, or in general defines the next generation environment by adopting DevOps, we tried two different approaches for this.
   * Aws centric infrastructure: We setup the whole environment using AWS console, though it served our purpose of fault tolerance, managing this infrastructure was not easy and also this solution was of no value when multiple cloud vendors were in picture.  
   * The last solution was criticized for being heavily dependent on AWS, hence this time around, we have introduced Terraform (https://www.terraform.io/), a cloud agnostic tool to manage infrastructure for multiple cloud vendors, basically, this solution adds a abstraction layer on top of cloud specific technologies and provides a unified platform to create, change, evolve and destroy infrastructure with ease. 

2. **Load-Balancing:** Our main concern when researching about this topic was to introduce dynamic and automated nature to load-balancing architecture, or to rephrase it, we were more concerned about service discovery and automated configuration of load balancer service. Hence below mentioned are the possible solutions,
   * [Consul](https://www.consul.io/) for service discovery and [Fabio](https://github.com/eBay/fabio) for load balancing, this [Blog](https://anujbhan.github.io/blogs/api-loadBalancing-airavata) explains in brief about this solution.
   * [Consul](https://www.consul.io/) for service discovery and [consul template](https://github.com/hashicorp/consul-template) plus [HAProxy](http://www.haproxy.org/) for load balancing.

**Blogs  by developers describing solution in detail:**

1. **Anuj Bhandar:** This blog explains in detail solution proposed, please read it [here](https://anujbhan.github.io/blogs/API-loadbalance-blog).

### Solution evaluations:

list the pitfalls, methodology, test graphs and ways to test fault tolerance

### Conclusion:

Explain why this solutions is good for Airavata

### Wiki for Code Instructions:

Refer this [page](https://github.com/airavata-courses/spring17-API-Server/wiki/Code-Running-Instructions) for instructions.

### Git Commits by Developers:

* **Anuj Bhandar:** Contributions to this Project Software Defined Environment, Infrastructure and CICD pipeline, please find my commit history [here](https://github.com/airavata-courses/spring17-API-Server/commits?author=anujbhan)

### Discussions on the Apache Airavata Developer List:

* **Anuj Bhandar:** 
  * Project startup --> [Here](http://mail-archives.apache.org/mod_mbox/airavata-dev/201701.mbox/%3C9b9d6144-1143-a9d4-0228-1df944c27b69%40gmail.com%3E)
  * Changes to load balancer and introduction of Terraform --> [Here](http://mail-archives.apache.org/mod_mbox/airavata-dev/201702.mbox/%3C1a9ac001-7055-e4a4-dc62-0661d3510b6d%40gmail.com%3E)
 



