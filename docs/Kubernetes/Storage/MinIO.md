# MinIO
*MinIO offers high-performance, S3 compatible object storage. Native to Kubernetes, MinIO is the only object storage suite available on every public loud, every Kubernetes distribution, the private cloud and the edge. MinIO is software-defined and is 100% open source under GNU AGPL v3.*


### CLI
Configure target/alias: `mc alias set minio/ http://<MINIO_INSTANCE>:<PORT> <USERNAME> <PASSWORD>`

Get bucket usage: `mc du <ALIAS>/<BUCKET>`

Get top disk: `mc support top disk <ALIAS>`

Remove objects recursive: `mc rm -r --force <ALIAS>/<BUCKET>/<PATH>/`

Remove objects & bucket: `mc rb --force <ALIAS>/<BUCKET>`

Get objects older than 30d: `mc find <ALIAS>/<BUCKET> --older-than 30d`

-> [Documentation](https://docs.min.io/docs/minio-client-complete-guide.html)


### CLI Pod
You can also run the MinIO CLI inside a pod running on Kubernetes.

- Deploy a pod like this:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: minio-mc
spec:
  containers:
  - name: minio-mc
    image: minio/mc:RELEASE.2023-02-16T19-20-11Z
    command: ["/bin/sh", "-ec", "sleep infinity"]
```
- Create a MinIO service account (for example in the MinIO GUI)
- Start the terminal of the newly created pod
- Configure the MinIO client:
```bash
mc alias set minio http://minio-svc:9000 <SERVICE_ACCOUNT_ACCESS_KEY> <SERVICE_ACCOUNT_SECRET_KEY>
```

## Remove a non-empty Bucket

```bash
# Configure MinIO-Client and Remove Bucket
mc alias set minio http://localhost:9000 <USER> <PASSWORD>
mc rb --force minio/<BUCKETNAME>
```



---
## Troubleshooting
### Error: InvalidAccessKeyId
*In my case this error occurs in the Velero (Backup) logs, but Velero is not responsible for this error.*

**Error**

**fail to validate backup store, rpc error: code = Unknown desc = InvalidAccessKeyId: The Access Key Id you provided does not exist in our records.**

**Cause**

_The error occurs very likely because Velero cannot login to the configured backup storage location. In my case this is MinIO. Velero tries this with a wrong or unconfigured MinIO User._

**Solution**

- Create the MinIO user that is configured in Velero or reconfigure Velero to use another user that is already configured in MinIO.

