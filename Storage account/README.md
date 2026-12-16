![Image](https://www.msp360.com/resources/wp-content/uploads/2017/10/1-07.png)

![Image](https://media2.dev.to/dynamic/image/width%3D1000%2Cheight%3D420%2Cfit%3Dcover%2Cgravity%3Dauto%2Cformat%3Dauto/https%3A%2F%2Fdev-to-uploads.s3.amazonaws.com%2Fuploads%2Farticles%2Fvla6bvobjknfda2cvawm.png)

---

# 🌐 Azure Storage — EVERYTHING IN ONE PLACE

## 1️⃣ What is Azure Storage?

**Microsoft Azure Storage** is a **storage platform**, not one service.

You **always start** with a **Storage Account**.

---

## 2️⃣ Storage Account (TOP LEVEL)

A **Storage Account** is:

* The **container of containers**
* A **security + billing boundary**
* Required for all storage services

```
Azure Storage
   |
   v
Storage Account
```

---

## 3️⃣ What lives INSIDE a Storage Account

```
Storage Account
│
├── Settings
│   └── Static website        (CONFIG ONLY)
│        ├── Index document = index.html
│        └── Error document = 404.html
│
├── Data storage              (ACTUAL DATA)
│   ├── Containers            ← Blob Storage
│   │    ├── $web             ← Static website files
│   │    │    ├── index.html
│   │    │    └── images/
│   │    └── backups
│   │
│   ├── File shares           ← File Storage
│   │
│   ├── Queues                ← Queue Storage
│   │
│   └── Tables                ← Table Storage
│
└── Other settings
```

---

## 4️⃣ Static Website — how it REALLY works

### Configuration (NO UPLOAD HERE)

```
Storage Account → Static website
```

* Tells Azure:

  * Which file is the homepage
  * Which file is the error page

### File Upload (REAL FILES)

```
Storage Account → Containers → $web
```

* Upload:

  * `index.html`
  * `css/style.css`
  * `js/app.js`

---

## 5️⃣ Website Request Flow (VERY IMPORTANT)

```
Browser
   |
   v
https://<name>.web.core.windows.net
   |
   v
Storage Account
   |
   v
Blob Storage
   |
   v
$web container
   |
   v
index.html
```

---

# 1. Azure Storage mental model

```text
Azure tenant
└── Subscription
    └── Resource group
        └── Storage account
            ├── Blob service
            │   └── Containers
            │       └── Blobs
            ├── File service
            │   └── File shares
            ├── Queue service
            └── Table service
```

A **storage account** is the security, networking, billing, performance and namespace boundary containing several storage services.

## Azure versus AWS

| Azure | AWS equivalent | Notes |
|---|---|---|
| Storage account | No exact S3 equivalent | Contains Blob, Files, Queues and Tables |
| Blob container | S3 bucket | Container names only need to be unique inside the storage account |
| Blob | S3 object | Data plus properties, metadata and tags |
| Blob name/prefix | S3 object key/prefix | Folders are normally virtual |
| Storage account key | S3 root-style shared credential | Broad, long-lived and high-risk |
| SAS token | S3 presigned URL | Delegated, permission-limited, time-limited access |
| Entra RBAC | AWS IAM roles/policies | Preferred authorization model |
| Managed identity | EC2/ECS/Lambda IAM role | Azure-hosted workload identity |
| Private Endpoint | S3 interface VPC endpoint | Gives storage a private IP in a VNet |
| Lifecycle policy | S3 lifecycle rule | Tier or delete data automatically |
| Blob versioning | S3 versioning | Retains previous blob versions |
| Immutable storage | S3 Object Lock | WORM retention and legal holds |

A storage account has globally unique endpoints:

```text
https://<account>.blob.core.windows.net
https://<account>.file.core.windows.net
https://<account>.queue.core.windows.net
https://<account>.table.core.windows.net
```

For this task:

```text
Account:   custconstgapppubeaus001
Service:   Blob
Container: mirror
Prefix:    opensuse-2/
Blob:      opensuse-2/updates/openSUSE:Factory:Update.repo
```

The complete URL is:

```text
https://custconstgapppubeaus001.blob.core.windows.net/mirror/opensuse-2/updates/openSUSE:Factory:Update.repo
```

---

# 2. Storage services

## Blob Storage

Azure's object storage and the closest equivalent to Amazon S3.

Typical uses:

- Software packages and artifacts
- Images and videos
- Backups and archives
- Logs
- Data lakes
- Static web content
- VM images and installation files

### Blob types

| Type | Purpose |
|---|---|
| **Block blob** | Normal files and objects; uploaded in blocks |
| **Append blob** | Append-oriented logs |
| **Page blob** | Random read/write pages; primarily VM disks |

Your RPMs and repository metadata are **block blobs**.

## Azure Files

Managed network file shares:

- SMB shares for Windows/Linux
- NFS in supported configurations
- Can be mounted as a filesystem

This is closer to **Amazon EFS or FSx**, not S3.

## Queue Storage

Simple message queue storage. Similar in purpose to SQS, although the feature set differs.

## Table Storage

Schemaless NoSQL key/value storage using partition and row keys. Conceptually closer to DynamoDB than S3.

## Data Lake Storage Gen2

Blob Storage with **hierarchical namespace** enabled:

- Real directories rather than only prefixes
- Directory-level ACLs
- Atomic directory operations
- Analytics-oriented `dfs.core.windows.net` endpoint

Your mirror uses ordinary Blob semantics: `opensuse-2/` is normally a name prefix, not a physical directory.

---

# 3. Management plane versus data plane

This distinction caused your `403`.

## Management plane

Controls the Azure resource:

- Create/delete storage account
- Change networking
- Read configuration
- List storage account keys
- Create role assignments if authorized
- Generate an account-key SAS through ARM

Typical roles:

- Reader
- Contributor
- Owner
- Storage Account Contributor

## Data plane

Controls the actual data:

- List containers
- List blobs
- Download blobs
- Upload, modify or delete blobs

Typical roles:

- Storage Blob Data Reader
- Storage Blob Data Contributor
- Storage Blob Data Owner

Your Admin access package gave you management-plane permissions, including access to the storage account keys, but did not give your Entra identity Blob data actions.

Therefore:

```text
Azure Portal using Access Key: works
AzCopy using Entra identity:   403 AuthorizationPermissionMismatch
```

The Portal explicitly showed:

```text
Authentication method: Access key
```

It used your management permission to retrieve an account key and then accessed the blobs with that key. It was not using your Entra data permissions.

---

# 4. Storage account access keys

Every storage account normally has two keys:

```text
key1
key2
```

Both provide broad Shared Key access to the account. Two keys exist to allow rotation:

1. Applications use key1.
2. Regenerate key2.
3. Move applications to key2.
4. Regenerate key1.

An account key is similar to a root-level secret:

- Long-lived
- Not tied to an individual
- Broad access
- Difficult to attribute to a specific user
- Can sign SAS tokens
- Must never be committed, logged or shared casually

Microsoft recommends disabling Shared Key access where possible and using Entra ID.

---

# 5. Shared Access Signatures

<img width="1918" height="778" alt="image" src="https://github.com/user-attachments/assets/af0404e3-41e0-4455-9df8-5e722b81721d" />

A **Shared Access Signature**, or SAS, is a signed token granting delegated access to selected storage resources.

A SAS controls:

- Resource or scope
- Allowed operations
- Start time
- Expiry time
- HTTPS requirement
- Optional source IP restriction
- Signature proving it was issued by an authorized key

A SAS looks like URL query parameters:

```text
?sv=...
&sr=c
&sp=rl
&st=...
&se=...
&spr=https
&sig=...
```

Important fields:

| Field | Meaning |
|---|---|
| `sv` | Storage API version |
| `sr` | Signed resource, such as blob or container |
| `sp` | Signed permissions |
| `st` | Start time |
| `se` | Expiry time |
| `spr` | Allowed protocol |
| `sip` | Optional IP range |
| `sig` | Cryptographic signature; the secret part |

Common Blob permissions:

| Letter | Permission |
|---|---|
| `r` | Read |
| `l` | List |
| `c` | Create |
| `w` | Write |
| `a` | Add |
| `d` | Delete |
| `t` | Tags |
| `m` | Move, where supported |
| `x` | Delete version, where applicable |

A SAS URL is effectively a temporary credential. Anyone possessing it can exercise its permissions until it expires or is invalidated.

## Three SAS types

### User delegation SAS — preferred

Signed with a temporary user-delegation key obtained through Microsoft Entra ID.

Advantages:

- Doesn't expose or depend directly on the storage account key
- Effective permissions depend on the issuing identity
- Better identity-based security model
- Recommended by Microsoft for Blob Storage

Requirement: the identity must have Blob data permissions and permission to generate a user-delegation key.

You couldn't use this because your Entra identity lacked Blob data permissions.

### Service SAS

Signed with a storage account key and limited to one storage service, such as Blob Storage.

It may target:

- One blob
- One container
- One file share
- One queue or table

**This is what your script generated:** a container-scoped **service SAS signed with the account key**.

It wasn't technically an “account SAS,” even though the storage account key signed it.

### Account SAS

Also signed with the account key, but can grant permissions across multiple services and resource types in the account.

For example, one token could cover Blob and File services. This is broader than needed for your task.

## Ad hoc SAS versus stored access policy

### Ad hoc SAS

Contains its own permissions and expiry.

- Not registered or individually tracked by Azure Storage
- Can't normally be revoked individually
- Stops working at expiry
- Rotating the signing account key invalidates it, but that can disrupt other clients

Your tokens were ad hoc SAS tokens.

### Service SAS with stored access policy

A service SAS can refer to a policy stored on the container.

The policy can be changed or deleted to revoke all associated SAS tokens. This is useful for managed, recurring access but unnecessary for a one-time three-hour operation.

User-delegation SAS and account SAS don't support stored access policies.

---

# 6. What happened during your copy

Your script performed this process:

1. You authenticated to Azure Resource Manager with Entra ID.
2. Your management role allowed the script to invoke the storage account's `ListServiceSas` operation.
3. Azure created:
   - Staging service SAS: `read + list`
   - Production preflight SAS: `read + list`
   - Production copy SAS: `read + create + write + list`
4. None included delete permission.
5. AzCopy used those tokens for Blob data-plane access.
6. Azure Storage copied the data directly between accounts.

The 8.97 GiB did **not** travel through your laptop:

```text
Staging Azure Storage ─────► Production Azure Storage
                             
Your laptop:
- requested the operation
- monitored progress
- recorded logs
```

This is called a **server-to-server copy**.

Your safety controls were:

- Fixed source and destination
- Fixed `opensuse-2/` prefix
- HTTPS only
- Short expiry
- No delete permission
- `--overwrite=false`
- Production required to be empty
- Source rechecked before copying
- 7,645 expected and 7,645 copied
- All size and MD5 values matched
- Important repository metadata was SHA-256 compared

---

# 7. Storage redundancy

Azure Storage can keep multiple copies of data.

| Option | Protection |
|---|---|
| **LRS** | Multiple copies in one datacenter |
| **ZRS** | Copies across availability zones in one region |
| **GRS** | Primary region plus asynchronously replicated secondary region |
| **RA-GRS** | GRS plus read access to secondary |
| **GZRS** | ZRS in primary plus replication to secondary region |
| **RA-GZRS** | GZRS plus secondary read access |

Important distinction:

- Redundancy protects against infrastructure failure.
- It isn't a replacement for backup.
- Replication can also replicate accidental deletion or corruption.

---

# 8. Blob access tiers

| Tier | Use | Trade-off |
|---|---|---|
| **Hot** | Frequently accessed | Higher storage cost, lower access cost |
| **Cool** | Infrequently accessed | Lower storage cost, higher access and minimum-retention charges |
| **Cold** | Rarely accessed | Lower storage cost, higher retrieval cost |
| **Archive** | Long-term offline storage | Cheapest storage; must be rehydrated before reading |

Software repositories usually need Hot or possibly Cool storage. Archive is unsuitable for active package downloads.

Lifecycle policies can automatically transition or delete blobs based on age.

---

# 9. Networking

Authorization and network access are separate gates:

```text
Request succeeds only when:
network allows it AND authentication is valid AND authorization permits it
```

## Public endpoint

Default endpoint:

```text
<account>.blob.core.windows.net
```

It may still be protected by:

- Storage firewall
- Selected networks
- IP allowlist
- Entra/RBAC or SAS

“Public endpoint” doesn't necessarily mean anonymous data.

## Service endpoint

Allows selected VNet subnets to reach the public storage endpoint over the Azure backbone. Storage still uses a public IP.

## Private Endpoint

Creates a private IP for a specific storage service in a VNet:

```text
<account>.privatelink.blob.core.windows.net
```

Private DNS normally makes the regular storage hostname resolve to that private IP from connected networks.

## Anonymous access

A Blob container can optionally allow anonymous reads:

- **Private:** no anonymous access
- **Blob:** anonymous reads of known blob URLs
- **Container:** anonymous blob reads and container listing

Anonymous write isn't supported. Microsoft recommends disabling anonymous access unless intentionally serving public content.

Your package mirror is intentionally exposed through an Application Gateway/public mirror hostname.

---

# 10. Data-protection features

Important Blob features include:

- **Soft delete:** recover deleted blobs for a retention period
- **Container soft delete:** recover deleted containers
- **Versioning:** preserve earlier blob versions
- **Snapshots:** read-only point-in-time blob copies
- **Immutability:** time-based WORM retention
- **Legal hold:** prevent modification/deletion until released
- **Change feed:** append-only history of changes
- **Point-in-time restore:** restore a storage account to an earlier state, where supported
- **Lifecycle management:** tier or delete old versions automatically

These settings matter because replication alone doesn't protect against operator mistakes.

---

# 11. Blob properties, metadata and tags

A blob consists of more than bytes:

- Blob name
- Content length
- Content type
- Content encoding
- Content language
- Cache control
- Content MD5
- ETag
- Last-modified time
- Access tier
- User metadata
- Blob index tags
- Lease state
- Versions/snapshots

## ETag

An ETag changes when a blob changes. Clients can use conditional requests:

```http
If-Match: "<known-etag>"
```

This prevents overwriting data that changed after it was read.

## Lease

A lease provides a distributed lock-like mechanism on a blob or container. It is often used for coordination and leader election.

---

# 12. How many ways can you access storage locally?

There are two separate questions:

1. **Which client/tool do you use?**
2. **How does that client authenticate?**

## Seven main client families

### 1. Azure Portal

Best for:

- Browsing
- Small uploads/downloads
- Inspecting settings
- Simple administrative operations

Authentication:

- Entra ID data role
- Account access key, if your management role can list keys

Not ideal for:

- Large recursive copies
- Automation
- Repeatable production changes

### 2. Azure Storage Explorer

Desktop GUI for Windows, macOS and Linux.

Best for:

- Browsing multiple accounts
- Uploading/downloading
- Managing containers and shares
- SAS-based access
- Viewing properties and metadata

Authentication options include Entra ID, SAS, connection strings and account keys.

Storage Explorer commonly invokes AzCopy for transfer operations.

### 3. Azure CLI and PowerShell

Best for scripting and administration.

Entra example:

```bash
az login

az storage blob list \
  --account-name mystorageaccount \
  --container-name mycontainer \
  --auth-mode login \
  --output table
```

This requires a Blob data role.

SAS example:

```bash
az storage blob list \
  --account-name mystorageaccount \
  --container-name mycontainer \
  --sas-token "$SAS_TOKEN"
```

PowerShell equivalents use `Az.Storage`.

### 4. AzCopy

Specialized high-performance transfer tool.

Best for:

- Large copies
- Recursive folder/prefix copies
- Storage-to-storage transfers
- Resumable and parallel transfers
- Dry runs and logs

Entra authorization:

```bash
az login
export AZCOPY_AUTO_LOGIN_TYPE=AZCLI

azcopy list \
  "https://mystorageaccount.blob.core.windows.net/mycontainer"
```

SAS authorization:

```bash
azcopy list \
  "https://mystorageaccount.blob.core.windows.net/mycontainer?$SAS_TOKEN"
```

Avoid putting real SAS tokens directly in shell history. Use environment variables or a protected script.

### 5. Azure SDKs

Available for:

- Python
- .NET
- Java
- JavaScript/TypeScript
- Go
- C++
- Others

Python using Entra credentials:

```python
from azure.identity import DefaultAzureCredential
from azure.storage.blob import BlobServiceClient

credential = DefaultAzureCredential()

client = BlobServiceClient(
    account_url="https://mystorageaccount.blob.core.windows.net",
    credential=credential,
)

for blob in client.get_container_client("mycontainer").list_blobs():
    print(blob.name)
```

`DefaultAzureCredential` can use:

- Developer Azure CLI login locally
- Environment credentials
- Workload identity
- Managed identity in Azure

This allows the same code to work locally and in Azure without embedding secrets.

### 6. REST API

Every tool ultimately uses Azure Storage's HTTPS REST API.

Example shape:

```http
GET https://account.blob.core.windows.net/container?restype=container&comp=list
Authorization: Bearer <Entra-token>
```

Or:

```http
GET https://account.blob.core.windows.net/container?restype=container&comp=list&<SAS>
```

Useful for:

- Custom integrations
- Debugging protocol behavior
- Languages without an SDK

Harder because you must implement paging, retries, signing, headers and error handling correctly.

### 7. Filesystem/protocol access

Depending on the storage service:

- **Azure Files SMB:** mount as a network drive
- **Azure Files NFS:** mount using NFS
- **BlobFuse2:** mount Blob Storage as a Linux filesystem
- **Blob NFS:** supported account configurations
- **SFTP:** Blob Storage with hierarchical namespace and SFTP enabled

These are useful when software expects filesystem semantics. BlobFuse doesn't magically turn object storage into a fully POSIX-compliant local disk; behavior and performance differ.

---

# 13. Main authentication methods

For Blob Storage, think of these primary authorization choices:

| Method | Recommended? | Best use |
|---|---|---|
| Entra user + RBAC | Yes | Engineers and administrators |
| Service principal + RBAC | Acceptable | Legacy/non-Azure automation |
| Managed identity + RBAC | **Preferred** | Azure-hosted workloads |
| Workload identity/OIDC + RBAC | **Preferred** | GitHub Actions, AKS and CI/CD |
| User-delegation SAS | Preferred SAS | Short delegated Blob access |
| Service SAS | Use carefully | Limited temporary resource access |
| Account SAS | Use very carefully | Temporary cross-service access |
| Shared account key | Avoid | Legacy compatibility/emergency |
| Anonymous read | Only intentionally | Public content |
| SFTP local user | Special case | SFTP access |

Managed identities, service principals and human users all ultimately use **Microsoft Entra ID**. They are identity types, not entirely different storage protocols.

---

# 14. Recommended security order

For new designs:

1. **Managed identity or workload identity with Entra RBAC**
2. **Human Entra identity with least-privilege data roles**
3. **User-delegation SAS for temporary delegated Blob access**
4. **Service SAS with limited scope and expiry**
5. **Account SAS only when genuinely required**
6. **Shared Key only for legacy/emergency cases**
7. **Anonymous access only for deliberately public files**

Additional controls:

- HTTPS only
- Private Endpoint where appropriate
- Disable public network access when possible
- Disable Shared Key when applications support Entra
- Short SAS lifetimes
- Never log SAS signatures
- Scope RBAC at the container where possible
- Enable soft delete/versioning
- Enable diagnostic logs
- Rotate account keys
- Avoid connection strings containing account keys

---

# 15. The main lesson from your task

You had:

```text
Management access: yes
Blob data access: no
```

That allowed the Portal to retrieve an account key and let your script generate an account-key-signed service SAS, but direct Entra-authenticated AzCopy failed.

A cleaner long-term design for an automated promotion workflow would use:

```text
GitHub Actions OIDC
        ↓
User-assigned managed/service identity
        ↓
Staging container: Storage Blob Data Reader
Production container: narrowly scoped Blob write access
        ↓
AzCopy server-to-server promotion
```

That avoids account keys and SAS creation entirely, gives the workflow an auditable identity, and supports least-privilege access.

<img width="1919" height="1080" alt="image" src="https://github.com/user-attachments/assets/09cd0419-5f21-4811-b37d-43d3860ab86c" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/7381b674-62e1-47f8-af8e-977ffcdf95d0" />
