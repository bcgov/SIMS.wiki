# Object Storage

## Useful links

Government VPN Required

* [Object Storage Management](https://mgmt.objectstore.gov.bc.ca/)

## Pre-requisites

Install the AWS S3 CLI

[Official Install Instructions](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html#getting-started-install-instructions)

### Mac Install

```console
brew install awscli
```

### Windows Windows

1. You need Admin rights

1. Download and run the [AWS CLI MSI installer](https://awscli.amazonaws.com/AWSCLIV2.msi) for Windows

    Alternatively, you can run the msiexec commands to run the MSI installer.

    ```console
    C:\> msiexec.exe /i https://awscli.amazonaws.com/AWSCLIV2.msi
    ```

### Verify

Using the CLI tooling you do not need to have VPN running.

Verify AWS CLI installed:

```console
> aws --version
aws-cli/2.16.10 Python/3.11.9 Darwin/23.5.0 source/arm64
>
```

Verify connectivity to SIMS local dev bucket:

You will need to get the config and credentials files from Jason/Stephen.  These files need to be added or appended in the .aws dictory or equivalent to verify using the CLI tooling.  

```console
> aws s3 ls s3://sims-local --profile sims-local
2024-07-30 13:47:39          0 Dymmy file to be uploaded.txt
>
```

At this point, you may want to try out ```aws s3 cp``` and ```aws s3 rm```

Note:  S3 Policy has been applied to prevent accessing the other buckets from outside of OpenShift.

## Application Integration

You will need a Javascript/Typescript library to interact with S3.  Libraries have not been evaluated yet but some to investigate include:

1. [AWS JS Client](https://github.com/aws/aws-sdk-js-v3/tree/main/clients/client-s3)
1. [NestJS S3](https://github.com/svtslv/nestjs-s3#readme)

## Configuring Object Storage

This section is still in progress.

### Initial Setup

Create User
Create Policy
Apply Policy

### Configuring new buckets

```console
aws s3api create-bucket --bucket bucket_name --profile sims-admin
```
