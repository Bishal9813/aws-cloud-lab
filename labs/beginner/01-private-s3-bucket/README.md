# Lab 01 — Create a private S3 bucket

Date: 12 December 2026 | Level: Beginner | Platform: KodeKloud

## Objective and result
Created an S3 bucket in us-east-1, verified all four bucket-level Block Public Access settings and inspected its ACL. All four exercise steps were evidenced by terminal output. KodeKloud grading and cleanup were not verified.

## Concepts
S3 (Simple Storage Service) stores objects (files and metadata) in buckets. Think of a bucket as a locked storage cabinet. IAM (Identity and Access Management) controls AWS permissions. A private bucket can still be accessed by authorized applications using IAM roles. An API is an interface through which software requests actions from a service.

## 1. Identify the AWS account
```bash
aws sts get-caller-identity
```
`aws` runs the AWS CLI; `sts` selects Security Token Service; `get-caller-identity` asks which identity is making the request, like `whoami` in Windows. Output included UserId (unique IAM identity identifier), Account (12-digit AWS account number), and Arn (Amazon Resource Name, the identity's unique resource address). The lab used an IAM user, not the AWS root user. Linux root and AWS root are separate identities.

## 2. Create the bucket
Replace ACCOUNT_ID with your own lab account number before executing these examples.
```bash
aws s3api create-bucket --bucket kk-private-s3-ACCOUNT_ID --region us-east-1
```
`aws` invokes the CLI; `s3api` selects low-level S3 API operations; `create-bucket` creates storage; `--bucket` supplies the name; the account suffix reduces naming collisions; `--region` selects the AWS region; `us-east-1` is Northern Virginia. S3 bucket names must be unique within the AWS partition. The actual successful command returned Location and BucketArn, confirming creation. Location identifies the bucket and BucketArn is its resource identifier.

## 3. Check public access protections
```bash
aws s3api get-public-access-block --bucket kk-private-s3-ACCOUNT_ID
```
`get-public-access-block` reads security configuration without changing it; `--bucket` selects the bucket. Observed output:
```json
{"PublicAccessBlockConfiguration":{"BlockPublicAcls":true,"IgnorePublicAcls":true,"BlockPublicPolicy":true,"RestrictPublicBuckets":true}}
```
- BlockPublicAcls: rejects new public ACL grants.
- IgnorePublicAcls: ignores public ACL grants.
- BlockPublicPolicy: rejects new public bucket policies.
- RestrictPublicBuckets: restricts access to buckets with public policies, with exceptions for authorized same-account identities and AWS service principals.

True means protection is enabled, not public access enabled.

## 4. Inspect the ACL
```bash
aws s3api get-bucket-acl --bucket kk-private-s3-ACCOUNT_ID
```
ACL means Access Control List, similar to Windows folder security permissions. `get-bucket-acl` reads grants; `--bucket` identifies the bucket. Sanitized observed result:
```json
{"Owner":{"ID":"REDACTED"},"Grants":[{"Grantee":{"ID":"REDACTED","Type":"CanonicalUser"},"Permission":"FULL_CONTROL"}]}
```
Owner is the owning account; Grants lists ACL permissions; Grantee receives a grant; CanonicalUser identifies an AWS account using its S3 canonical ID. FULL_CONTROL combines bucket ACL permissions; it does not override IAM or other security controls. The owner and grantee IDs matched, with no public ACL grant. Like a bank owning a locker and granting a key to itself. Other authorized IAM identities may still access the bucket; the ACL is not a complete inventory of effective access.

## Troubleshooting
Initially received ParamValidation: required argument --bucket. The command was incomplete and a backslash followed by a space escaped that space instead of continuing the line. Fixed by supplying the bucket name and region in one complete command. In Bash, a line-continuation backslash must immediately precede a newline. No bucket was created by the failed commands.

## Production example
A hospital might store reports in private S3 storage. An application role could read only its required report, while a backup role has separately scoped access. Public access remains blocked. Production patient data also requires appropriate encryption, logging, access reviews and compliance controls. Least privilege means granting only the access necessary for the job.

## Evidence and next steps
- [x] Identify lab account
- [x] Create bucket
- [x] Verify all four public access protections
- [x] Verify owner-only ACL grant
- [ ] Add sample object in the next exercise
- [ ] Test EC2 role access in a later exercise
- [ ] Confirm cleanup after dependent exercises

Evidence is sanitized terminal output, not screenshots. Account IDs, IAM identifiers and canonical IDs were redacted for this public portfolio. Never publish access keys, secret keys or session tokens. Do not delete the bucket before dependent lab tasks are finished.

Source: KodeKloud practical exercise; explanations and troubleshooting based on my guided lab session.
