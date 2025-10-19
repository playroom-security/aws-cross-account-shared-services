# aws-cross-account-shared-services

Suppose your company `Playroom Films` are trying to migrate most of their On-prem resources to AWS. One of the core responsibilities was to:

- Provide shared services for all aspects of the business in AWS such Access Management, Access contro, networking, logs storage and management.
- Segmentation of core business areas.
- Application of an enterprise-wide policy for all segmented accounts
- Consolidated billing across all multiple accounts
- Identity and Access management for all accounts

Some of the core shared services that would exist on all business areas would be:

- Management account
- Log Archive account
- Security account
- Networking account
- Shared Services account
- Business Areas accounts
- Tooling account

## Multi-Account Landing Zone accounts

![aws-organization](/Assets/architecture.svg)
