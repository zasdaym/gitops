# Postgres credentials

The Password generator supplies a random 32-character password to PushSecret.
PushSecret creates `/npr/postgres/POSTGRES_PASSWORD` in AWS Parameter Store only if it is
missing. It preserves existing values and leaves the remote secret in place
when PushSecret is deleted.

ExternalSecret reads the password into the `postgres` Kubernetes Secret. It requires `POSTGRES_PASSWORD` to exist
before syncing. Postgres consumes only this provider-backed Secret.

The `aws-ssm` store uses an IAM user that can read and write parameters under
`/npr/` in `ap-southeast-3`. Values are stored as plain `String`
parameters, so reading them never uses KMS.

For an existing database, keep its current password in Parameter Store before syncing.
Generating a password does not change the password in an initialized database.

ExternalSecret owns the Kubernetes Secret, so deleting ExternalSecret also
deletes that Secret. The Parameter Store value remains available for recovery.
