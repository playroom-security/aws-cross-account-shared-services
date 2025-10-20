# aws-cross-account-shared-services

Suppose your company `Playroom Films` are trying to migrate most of their On-prem resources to AWS. One of the core responsibilities was to:

- Provide shared services for all aspects of the business in AWS such Access Management, Access contro, networking, logs storage and management.
- Segmentation of core business areas.
- Application of an enterprise-wide policy for all segmented accounts
- Consolidated billing across all multiple accounts
- Identity and Access management for all accounts

Some of the core shared services that would exist on all business areas could be:

- Management account
- Log Archive account
- Security account
- Networking account
- Shared Services account
- Business Areas accounts
- Tooling account

## Multi-Account Landing Zone accounts

![aws-organization](/Assets/architecture.svg)

AWS Organization is an AWS service that helps you centrally govern your environment as you grow and scale your workloads on AWS. Using AWS Organizations, you can programmatically create new AWS accounts and allocate resources, group accounts to reflect your business needs, and apply policies for these groups to help ensure compliance.

## AWS Control Tower

AWS Control Tower offers the easiest way to set up and govern a secure, multi-account AWS environment based on AWS best practices. With just a few clicks in the AWS Management Console, you can set up your landing zone, which is a well-architected, multi-account AWS environment. AWS Control Tower automates the setup of your environment, incorporating best practices for security and compliance, while also providing ongoing governance through guardrails.


