### ECS
- [resource aws ecs task definition & task | line 58](https://github.com/hackforla/incubator/blob/main/terraform-modules/service/task_definition.tf) 
- [resource aws ecs service & fargate        | line 1](https://github.com/hackforla/incubator/blob/main/terraform-modules/service/fargate.tf)  
- [resource aws ecs service & ec2     | line 2](https://github.com/hackforla/incubator/blob/main/terraform-modules/service/ecs_ec2.tf) 
- [resource aws ecs service & ec2     | line 2](https://github.com/hackforla/incubator/blob/main/terraform-modules/service/ecs_ec2.tf) 
- [resource aws_ecs_task_definition & task | line 10 ](https://github.com/hackforla/incubator/blob/main/terraform-modules/redis/main.tf)
- [resource aws_ecs_service & svc | line 21]( https://github.com/hackforla/incubator/blob/main/terraform-modules/redis/main.tf)
- [resource aws_ecs_cluster & cluster | line 2](  https://github.com/hackforla/incubator/blob/main/terraform-modules/ecs/main.tf)
- [resource aws_ecs_capacity_provider & this | line 15]( https://github.com/hackforla/incubator/blob/main/terraform-modules/ecs/main.tf)
- [resource aws_ecr_repository & this | line 20]( https://github.com/hackforla/incubator/blob/main/terraform-modules/ecr/main.tf)

### IAM
- [resource aws_iam_role & this | line 1 ](https://github.com/hackforla/incubator/blob/main/terraform-modules/multi-tenant-database/iam.tf)
- [resource aws_iam_role_policy_attachment & this | line 18 ](https://github.com/hackforla/incubator/blob/main/terraform-modules/multi-tenant-database/iam.tf)
- [resource aws_iam_policy & this | line 23]( https://github.com/hackforla/incubator/blob/main/terraform-modules/multi-tenant-database/iam.tf )
- [resource aws_iam_role & ecs_task_execution_role | line 2]( https://github.com/hackforla/incubator/blob/main/terraform-modules/ecs/iam.tf)
- [resource aws_iam_role_policy_attachment & ecs_task | line 23]( https://github.com/hackforla/incubator/blob/main/terraform-modules/ecs/iam.tf)
- [resource aws_iam_instance_profile & ecs-instance | line 29 ](https://github.com/hackforla/incubator/blob/main/terraform-modules/ecs/iam.tf)
- [resource aws_iam_role & ecs-instance-role | line 34 ](https://github.com/hackforla/incubator/blob/main/terraform-modules/ecs/iam.tf)
- [resource aws_iam_role_policy_attachment & ecs-instance-role-attachment | line 52]( https://github.com/hackforla/incubator/blob/main/terraform-modules/ecs/iam.tf)
- [resource aws_iam_service_linked_role & ecs | line 57 ](https://github.com/hackforla/incubator/blob/main/terraform-modules/ecs/iam.tf )
- [resource aws_iam_user & gha_user | line 3 ]( https://github.com/hackforla/incubator/blob/main/terraform-modules/cicd_integration/main.tf)
- [resource aws_iam_user_key  & gha_keys | line 10 ](https://github.com/hackforla/incubator/blob/main/terraform-modules/cicd_integration/main.tf)
- [resource aws_iam_user_policy & gha_policy | line 14]( https://github.com/hackforla/incubator/blob/main/terraform-modules/cicd_integration/main.tf)
- [resource aws_iam_instance_profile & bastion_profile | line 1]( https://github.com/hackforla/incubator/blob/main/terraform-modules/bastion/iam.tf)
- [resource aws_iam_role & role | line 6]( https://github.com/hackforla/incubator/blob/main/terraform-modules/bastion/iam.tf)
- [resource aws_iam_role_policy_attachment & bastion | ](https://github.com/hackforla/incubator/blob/main/terraform-modules/bastion/iam.tf)
- [resource aws_iam_policy & policy | line 34 ](https://github.com/hackforla/incubator/blob/main/terraform-modules/bastion/iam.tf)
### security & monitoring
- [resource aws cloudwatch log group & cwlogs | line 74 ](https://github.com/hackforla/incubator/blob/main/terraform-modules/service/task_definition.tf)
- [resource aws route53 record & www     | line 7](  https://github.com/hackforla/incubator/blob/main/terraform-modules/service/r53.tf )
- [resource aws_security_group & redis_sg | line 41]( https://github.com/hackforla/incubator/blob/main/terraform-modules/redis/main.tf)
- [resource aws_security_group &  db | line 1]( https://github.com/hackforla/incubator/blob/main/terraform-modules/rds/sg.tf)
- [resource aws_security_group & this | line 1 ](https://github.com/hackforla/incubator/blob/main/terraform-modules/multi-tenant-database/sg.tf)
- [resource aws_security_group & ecs_instance | line 61 ](https://github.com/hackforla/incubator/blob/main/terraform-modules/ecs/ec2.tf)
- [resource aws_security_group & bastion | line 1]( https://github.com/hackforla/incubator/blob/main/terraform-modules/bastion/sg.tf )
- [resource aws_security_group_rule & ssh_ingress | line 9 ](https://github.com/hackforla/incubator/blob/main/terraform-modules/bastion/sg.tf)
- [resource aws_security_group_rule &  bastion_all_egress | line 18 ]( https://github.com/hackforla/incubator/blob/main/terraform-modules/bastion/sg.tf)
- [resource aws_security_group & alb | line 9 ](https://github.com/hackforla/incubator/blob/main/terraform-modules/applicationlb/main.tf)
### DB
- [resource aws_db_instance & this | line 4 ](https://github.com/hackforla/incubator/blob/main/terraform-modules/rds/main.tf)
- [resource aws_db_subnet_group &  this | line 46]( https://github.com/hackforla/incubator/blob/main/terraform-modules/rds/main.tf)
- [resource aws_lambda_function & create_db | line 1 ]( https://github.com/hackforla/incubator/blob/main/terraform-modules/multi-tenant-database/main.tf)
### autoscaling
- [resource aws_appautoscaling_target & ecs target| line 5]( https://github.com/hackforla/incubator/blob/main/terraform-modules/service/ecs_autoscaling.tf)
- [resource aws_appautoscaling_policy & ecs_autoscale_memory| line 13 ](https://github.com/hackforla/incubator/blob/main/terraform-modules/service/ecs_autoscaling.tf)
- [resource aws_appautoscaling_policy & ecs_autoscale_cpu| line 29]( https://github.com/hackforla/incubator/blob/main/terraform-modules/service/ecs_autoscaling.tf)
- [resource aws_autoscaling_group & bastion | line 27]( https://github.com/hackforla/incubator/blob/main/terraform-modules/bastion/asg.tf)
### lb
- [resource aws_lb_target_group & this | line 1 ]( https://github.com/hackforla/incubator/blob/main/terraform-modules/service/alb_resources.tf)
- [resource aws_lb_listener_rule & static | line 24]( https://github.com/hackforla/incubator/blob/main/terraform-modules/service/alb_resources.tf)
- [resource aws_lb & alb | line 1 ]( https://github.com/hackforla/incubator/blob/main/terraform-modules/applicationlb/main.tf)
- [resource aws_lb_listener & http_redirect | line 41](  https://github.com/hackforla/incubator/blob/main/terraform-modules/applicationlb/main.tf)
- [resource aws_lb_listener & ssl |line 57](  https://github.com/hackforla/incubator/blob/main/terraform-modules/applicationlb/main.tf)
- [resource aws_lb_listener_certificate & example | line 78  ](https://github.com/hackforla/incubator/blob/main/terraform-modules/applicationlb/main.tf)
### lambda
- [resource aws_lambda_function & create_db | line 1](  https://github.com/hackforla/incubator/blob/main/terraform-modules/multi-tenant-database/main.tf)
- [resource aws_lambda_layer_version & python-sqlalchemy | line 34]( https://github.com/hackforla/incubator/blob/main/terraform-modules/multi-tenant-database/main.tf)
- [resource aws_launch_configuration & bastion | line 10]( https://github.com/hackforla/incubator/blob/main/terraform-modules/bastion/asg.tf)
#### Unsorted
- [resource aws_service_discovery_service & sd_service| line 1]( https://github.com/hackforla/incubator/blob/main/terraform-modules/redis/service_discovery.tf)
- [resource aws_route53_zone & www | line 7 ]( https://github.com/hackforla/incubator/blob/main/terraform-modules/r53/main.tf)
- [resource aws_service_discovery_private_dns_namespace & this | line 1 ]( https://github.com/hackforla/incubator/blob/main/terraform-modules/private-dns/main.tf)





