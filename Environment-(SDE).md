## **In search of the perfect software defined environment !!!**

The Environment currently setup at AWS is described here,

![AutoScale.png](https://github.com/airavata-courses/spring17-API-Server/blob/wiki-content/wiki-content/AutoScale.png)

There are many parts to this environment setup, lets break them into parts:
 
1. **AutoScaling Group:** We have used the autoscaling feature of AWS to handle fault tolerance with our spot instances, Since the spot instances are prone to go offline at any time, we need to set up a fault tolerant SDE to handle these scenario's, i.e automatically bring up a new instance with all the data and configuration for the api-server to run on instance start-up, in case a spot instance goes offline.

2. **Launch Configuration:** Every Autoscaling group is ideally assigned to launch configuration, essentially providing the group with all the configuration and the data to bring up a new instance. We have provided a launch script ([userdata.sh](https://github.com/airavata-courses/spring17-API-Server/blob/master/build-scripts/userdata.sh)), which basically sets up the newly booted system by installing the essentially software components to build, deploy and run the API-Server.

3. **Pre baked AMI (Amazon Machine Image):** Why ? Coz we need to setup the newly booted spot instances to work with our already configured CICD pipeline, and to accomplish that, the VM's should have access to Amazon access keys, which are brewed into the custom Linux OS image. This very setup is not the perfect, Ideally a secret management engine ([Vault](https://www.vaultproject.io/)) is used in production environment.

4. **Amazon spot instances:** Spot instances have been used to keep the costs low, and also test our soon to developed load balancer for api-gateway. The AutoScaling group will keep the instances alive until the bid price is less than the market price.

The Api-gateway repository is setup for CICD pipeline, and deploys the code on both instances upon GitHub commits. 

***

## The full infrastructure is now setup with load balancer, and here is how it looks...

![EnvWithLoadBalancer.png](https://github.com/airavata-courses/spring17-API-Server/blob/wiki-content/wiki-content/EnvWithLoadBalancer.png)

**Brief**: As we already had the API servers setup in our last step, we added the load balancing capability with the help of HAproxy and consul, therefore the whole setup now consist of 2 AutoScaling Groups and 3 instances as shown in the figure. Below are the changes to existing components followed by a description of new components and why did we chose them.

**Changes:**
* Pre-Baked AMI, Now it has all of our public keys baked into them, eliminating the manual procedure of adding keys
* Some changes to userdata.sh script and Code deploy scripts to accommodate the consul installation on all three instances
* Created a Separate branch for load balancer with CI/CD enabled, this branch will only deploy to load-balancer instance

###**New Components**

1. **Consul:**
2. **HAproxy:**  
3. **Service discovery:**

// Content coming up soon, bear with us !!!