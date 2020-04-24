- Create a pair of keys ```EC2 > Key pairs```
  - create *.pem file
- navigate to ```Identity and Access Management (IAM)```
  - Your Security Credentials
     - Access keys (access key ID and secret access key)

```json
{
  "variables": {
    "aws_access_key": "<Your Security Credentials>",
    "aws_secret_key": "<Your Security Credentials>",
    "aws_region": "<server>",
    "source_ami": "ami-<serial>",
    "instance_type": "t2.micro"
  },
  "builders": [
    {
      "type": "amazon-ebs",
      "access_key": "{{user `aws_access_key`}}",
      "secret_key": "{{user `aws_secret_key`}}",
      "region": "{{ user `aws_region` }}",
      "associate_public_ip_address": true,
      "source_ami": "{{user `source_ami`}}",
      "instance_type": "{{user `instance_type`}}",
      "ssh_username": "ubuntu",
      "ssh_keypair_name": "<name pem file>",
      "ssh_private_key_file": "<name pem file>.pem",
      "disable_stop_instance": "false",
      "shutdown_behavior": "stop",
      "ami_name": "packer-{{timestamp}}",
      "ami_description": "test_description",
      "tags": {
        "Name": "t2.micro-ami-{{isotime}}",
        "OS_Version": "Amazon Linux",
        "Release": "{{isotime}}",
        "Runner": "EC2"
      }
    }],
       "provisioners": [
        {
          "type": "shell",
          "inline": [
            "sudo apt-get update", "sudo apt-get install ansible -y"]
        }
      ]
}


```