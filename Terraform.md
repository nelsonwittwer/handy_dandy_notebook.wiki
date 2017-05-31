# Basics

## Resources
```
resource "aws_instance" "example" {
  ami           = "ami-2757f631"
  instance_type = "t2.micro"
}
```

Resource block has two strings before the opening block: resource type and name.

## Variables
### Hard Coded
```
variable "aws-region" {
  default = "us-east-1"
}

provider "aws" {
  region = "${var.aws-region}"
}
```

### Maps
```
variable "amis" {
  type = "map"
  default = {
    "us-east-1" = "ami-b374d5a5"
    "us-west-2" = "ami-4b32be2b"
  }
}

resource "aws_instance" "instance1" {
  ami             = "${lookup(var.amis, var.region)}"
  instance_type   = "t2.micro"
}
```

```
${var.amis["us-east-1"]}
```

## Examples
[This is an AWS authored example for a multi-tier complex app](https://github.com/awslabs/apn-blog/tree/master/terraform_demo)
