**#The-Provider-Block**

provider "aws" {

  region = "us-east-1"

}



\#The-VPC-Block

module "vpc" {

  source = "terraform-aws-modules/vpc/aws"



  name = "olaab-vpc"

  cidr = "10.0.0.0/16"



  azs             = \["us-east-1a", "us-east-1b"]

  private\_subnets = \["10.0.1.0/24", "10.0.2.0/24"]

  public\_subnets  = \["10.0.101.0/24", "10.0.102.0/24"]



  enable\_nat\_gateway = true

  enable\_vpn\_gateway = true



  tags = {

    Terraform = "true"

    Environment = "dev"

  }

}







**#The EKS Block that allows me chose the ec2-type I want:**

module "eks" {

  source  = "terraform-aws-modules/eks/aws"

  version = "~> 21.0"



  name               = "olaab-cluster"

  kubernetes\_version = "1.33"



  addons = {

    coredns                = {}

    eks-pod-identity-agent = {

      before\_compute = true

    }

    kube-proxy             = {}

    vpc-cni                = {

      before\_compute = true

    }

  }



**  # Optional**

  endpoint\_public\_access = true



  # Optional: Adds the current caller identity as an administrator via cluster access entry

  enable\_cluster\_creator\_admin\_permissions = true



  vpc\_id                   =  module.vpc.vpc\_id

  subnet\_ids               = module.vpc.private\_subnets

  control\_plane\_subnet\_ids = module.vpc.private\_subnets



**  # EKS Managed Node Group(s)**

  eks\_managed\_node\_groups = {

    example = {

      name           = "eks-k8s-instance"

      # Starting on 1.30, AL2023 is the default AMI type for EKS managed node groups

      ami\_type       = "AL2023\_x86\_64\_STANDARD"

      instance\_types = \["t2.small"]



      min\_size     = 1

      max\_size     = 2

      desired\_size = 1

      subnet\_ids               = module.vpc.public\_subnets

&nbsp;     associate\_public\_ip\_address = true	

    }

  }



  tags = {

    Environment = "dev"

    Terraform   = "true"

  }

}



