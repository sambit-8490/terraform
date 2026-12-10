## Architecture

![Terraform S3 static website architecture](terraform-s3-project.png)







# Static Website on AWS S3 with Terraform

A practice project that hosts a static website on Amazon S3 using Terraform.

## What it creates

- An S3 bucket
- Bucket ownership controls and public access block settings
- A bucket policy allowing public read access
- `index.html`, `error.html` and `profile.png` uploads
- Static website hosting configuration

## Project files

| File | Purpose |
|---|---|
| `provider.tf` | AWS provider (5.10.0) and region (`us-east-1`) |
| `variables.tf` | Bucket name |
| `main.tf` | S3 resources and website URL output |
| `index.html` | Home page |
| `error.html` | Error page |
| `profile.png` | Image asset |

## Prerequisites

- Terraform installed
- An AWS account
- AWS credentials: an IAM role on EC2, or `aws configure`
- Permission to manage S3

## Usage

Bucket names are globally unique. Change `bucketname` in `variables.tf` if yours is taken.

```bash
terraform init
terraform fmt
terraform validate
terraform plan -out=tfplan
terraform apply tfplan
terraform output websiteendpoint
```

Open `http://<websiteendpoint>` in your browser.

## Drift detection

Drift happens when a resource is changed outside Terraform, for example in the AWS Console, so AWS no longer matches your code.

### How to find it

```bash
terraform plan
```

Look for `Objects have changed outside of Terraform` and the proposed actions at the bottom. `No changes` means AWS matches your code for the settings Terraform tracks.

### How to solve it

**Undo the manual change (keep the code):**

```bash
terraform plan -out=tfplan
terraform apply tfplan
```

**Keep the manual change:** update the `.tf` files to match, then run `terraform plan` until it shows `No changes`.

### Example from this project

Static website hosting was turned off manually. `terraform plan` showed `1 to add`, and `terraform apply` recreates the website configuration.

### Command reference

| Command | Purpose |
|---|---|
| `terraform plan -refresh-only` | Show changes made outside Terraform |
| `terraform apply -refresh-only` | Record those changes in state only |
| `terraform plan` | Show what must change to match the code |
| `terraform apply` | Make AWS match the code |

## Cleanup

```bash
terraform destroy
```

## Security notes

- Everything in this bucket is publicly readable. Do not upload private files.
- S3 website endpoints support HTTP only. Use CloudFront for HTTPS.
- Never commit access keys or state files to Git.
