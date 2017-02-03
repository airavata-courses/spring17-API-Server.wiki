![Apache Airavata](http://airavata.apache.org/assets/img/airavata-brand.png) 
#Apache Airavata
##**Welcome to the spring17-API-Server wiki!**

A mock thrift service to mimic the behaviour of api-gateway in Apache Airavata, this repository purpose is to solve some of the actual issue's effecting the airavata's development. For more information on the problem descriptions please refer : [Airavata Courses](http://courses.airavata.org/).

###Theme: API Gateway Load Balancing

Our first task is to improve upon the load balancing capabilities of Apache Airavata, API gateway is a part of Airavata's middleware service, providing the essential abstraction and security needed to several micro-services deployed as Component programming interfaces. API gateway is deployed on a single instance in production, hence is the single point of failure for the whole middleware service, therefore this repository will serve as the test bench for trying out all the load balancing and infrastructural technologies and come up with a feasible solution for Airavata. Please refer [Airavata Docs](http://airavata.apache.org/learning.html) for more details about the architecture.

For solution to the above mentioned Theme, here is a blog written by Anuj Bhandar, one of the students working on this theme, [Blog Link](https://anujbhan.github.io/blogs/api-loadBalancing-airavata)

