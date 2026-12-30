# API en EC2 con Terraform

Internet -> ALB (80, subredes públicas) -> Auto Scaling Group (8080, subredes privadas).
Salida por NAT Gateway y acceso a las instancias solo por SSM Session Manager.

## Uso

    cd Infraestructura
    terraform init \
      -backend-config="bucket=TU_BUCKET" \
      -backend-config="key=dev/terraform.tfstate" \
      -backend-config="region=us-east-1"
    terraform validate
    terraform plan -var-file=../conf/dev.tfvars
    terraform apply -var-file=../conf/dev.tfvars
    curl http://$(terraform output -raw alb_dns_name)/health

Para prod usa `key=prod/terraform.tfstate` (con `terraform init -reconfigure`) y `prod.tfvars`.

Acceso a una instancia: `aws ssm start-session --target ID_INSTANCIA`
(requiere el plugin de Session Manager).

Al terminar: `terraform destroy -var-file=../conf/dev.tfvars`.
NAT Gateway y ALB tienen costo por hora.

## Decisiones

- dev usa un solo NAT Gateway para ahorrar; prod usa uno por zona.
- El ALB usa HTTP. Para producción real falta HTTPS con un certificado de ACM.
