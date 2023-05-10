## **1. Create security group**
VD: SG for Load balancer , webserver(EC2)

## **2. Creating Autoscaling Group**
An Autoscaling group is a logical group of EC2 instances that share a similar configuration.
This AWS service monitors the EC2 instances and automatically adjusts the running count by adding/removing EC2 instances, ensuring that a desired number of servers (EC2 instances) are always up and running.

### Autoscaling group has 2 elements , such as:
 **A Scaling Policy** is the criteria used to decide when to Add or Remove Servers from your Auto Scaling Group.
Running the servers 24 hours a day costs money. So, It's best to have criteria/conditions, called Scaling policy, that will turn those servers off when they are not needed and then turn them back on demand.

 **A Launch configuration** Note that all the EC2 instances running as a part of an autoscaling group share a common configuration, such as AMI, instance-type, security-group, key pair, etc. All these configurations are saved in a separate resource: Launch configuration
