# terraform-s3-static-website
> **Sachin Gate** · AWS & DevOps Engineer · [GitHub](https://github.com/gatesachin1) · [LinkedIn](https://www.linkedin.com/in/sachin-gate/)

---

## Overview
Provisions an **AWS S3 static website** using Terraform with bucket policy, website hosting configuration, and sample HTML pages.

## Project Structure
```
root/
├── provider.tf     # AWS provider
├── resource.tf     # S3 bucket, website config, bucket policy
├── output.tf       # Website endpoint URL output
├── index.html      # Main webpage
└── error.html      # Error page
```

## Usage
```bash
git clone https://github.com/gatesachin1/terraform-s3-static-website
cd terraform-s3-static-website
terraform init
terraform apply
```

## Tech Stack
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazon-aws&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white)
![S3](https://img.shields.io/badge/Amazon_S3-569A31?style=flat&logo=amazon-s3&logoColor=white)
