Welcome to the terraform wiki!


 ### Installing and configuring Terraform

## Sources
https://github.com/Cloud-Yeti/aws-labs/tree/master/terraform-aws
https://www.youtube.com/watch?edufilter=NULL&v=RA1mNClGYJ4

Creating installation directory
*********************************
mkdir /home/user/terraform

#####Check your version at https://www.terraform.io/downloads.html

wget https://releases.hashicorp.com/terraform/0.13.4/terraform_0.13.4_linux_amd64.zip

Unzipping
************
unzip arquivo do terraform.zip

Adding Terraform to the PATH
*******************************
(On linux)
echo $"export PATH=\$PATH:$(pwd)" >> ~/.bash_profile
source ~/.bash_profile

#### Creating Lab Directory

mkdir ./terraform-lab

#### Minimal Terraform Creation File

provider "aws" {
  access_key = "ACCESS_KEY_HERE"
  secret_key = "SECRET_KEY_HERE"
  region     = "us-east-1"
}

resource "aws_instance" "example" {
  ami           = "ami-2757f631"
  instance_type = "t2.micro"
}
