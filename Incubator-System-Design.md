### Overview
Incubator manages AWS resources via Terraform. By utilizing Docker images, Incubator can organize several apps to share singular resources for cost-efficiency. 

Traditionally, each app will have to allocate their own DNS, load balancer, and database. With Incubator, these apps share these resources. 

### System Design Diagram 
![image](https://user-images.githubusercontent.com/6300995/185260138-7bf7f77a-c492-4a0d-bab4-9a55c1fa4585.png)

Note: we have since moved onto `Fargate` instead of EC2 for the compute layer. AWS Fargate's "pay-as-you-go" model is more cost-effective for lower traffic. 

A single stack, app, or `Docker image` is represented by 

![image](https://user-images.githubusercontent.com/6300995/185260341-ac0ac0ee-3533-4515-9322-465149fa29f8.png)
