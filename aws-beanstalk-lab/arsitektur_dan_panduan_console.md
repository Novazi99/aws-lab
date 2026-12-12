# Arsitektur AWS & Panduan Console — Koperasi Merah Putih (Blue/Green Deployment)

Dokumen ini memetakan seluruh infrastruktur yang didefinisikan pada direktori `aws-beanstalk-lab` ke dalam **diagram arsitektur** dan **panduan langkah demi langkah di AWS Management Console** (Region default: `ap-southeast-1` / Singapore, prefix resource: `koperasi-merah-putih-prod`).

---

## 1. Diagram Arsitektur Sistem

### A. Arsitektur Jaringan, Compute, Storage & Database
> **Diagram Arsitektur:** 

![Arsitektur AWS - Koperasi Merah Putih](./arsitektur-aws-koperasi.png).


> **Flow Arsitektur:** 
```mermaid
flowchart TB
    User(["Pengguna / Browser"])
    GitHub(["GitHub Repository & Actions (OIDC)"])
    Amplify["AWS Amplify\nkoperasi-merah-putih-prod-frontend\n(Static HTML + SPA Rules)"]

    subgraph AWS["AWS Cloud (ap-southeast-1)"]
        Secrets["AWS Secrets Manager\nkoperasi-merah-putih-prod-db-credentials"]
        DDB[("Amazon DynamoDB (3 Tabel)\n- app-logs\n- api-requests\n- deployments")]
        S3Deploy[("S3 Deployment Bucket\nVersioning + AES256 + ALB Logs")]
        S3App[("S3 App Storage Bucket\nCORS + Lifecycle IA 30d")]
        CW["CloudWatch Logs & Alarms\n+ AWS X-Ray"]

        subgraph APIGW_BOX["Serverless API Tier"]
            APIGW["API Gateway REST (Regional)\nStage: prod | Usage Plan: 1M/bln\n/items, /items/{id}, /health"]
        end

        subgraph VPC["VPC: koperasi-merah-putih-prod-vpc (10.0.0.0/16)"]
            IGW["Internet Gateway"]

            subgraph PUB["Public Subnets (10.0.1.0/24 & 10.0.2.0/24)"]
                ALB["Application Load Balancer\nkoperasi-merah-putih-prod-alb\nSG: alb-sg (80, 443)"]
                NAT["NAT Gateway\n(di Public Subnet 1 + EIP)"]
            end

            subgraph PRIV["Private Subnets (10.0.11.0/24 & 10.0.12.0/24)"]
                subgraph EB["Elastic Beanstalk (Node.js 20, t3.micro)"]
                    EBBlue["Env BLUE (koperasi-blue)\nTG: blue (Weight 100/0)\nSG: eb-sg (80, 8080)"]
                    EBGreen["Env GREEN (koperasi-green)\nTG: green (Weight 0/100)\nSG: eb-sg (80, 8080)"]
                end

                subgraph LAM["AWS Lambda (Node.js 20.x, 128MB, SG: lambda-sg)"]
                    LGet["api-get (GET /items, /items/{id})"]
                    LPost["api-post (POST/PUT/DELETE /items)"]
                end

                EFS[("Amazon EFS\nMount Targets + AP /app-data & /uploads\nSG: efs-sg (NFS 2049)")]
                RDS[("Amazon RDS MySQL 8.0\ndb.t3.micro, 20GB gp2\nSG: rds-sg (3306)")]
            end

            VPCE_S3["VPC Gateway Endpoint: S3"]
            VPCE_DDB["VPC Gateway Endpoint: DynamoDB"]
        end
    end

    User -->|"HTTPS"| Amplify
    User -->|"HTTP :80"| IGW --> ALB
    Amplify -->|"VITE_API_URL (HTTPS)"| APIGW
    ALB -->|"Path /api/* (301 Redirect)"| APIGW
    ALB -->|"Weighted Forward (Blue/Green)"| EBBlue
    ALB -->|"Weighted Forward (Blue/Green)"| EBGreen

    APIGW -->|"AWS_PROXY"| LGet
    APIGW -->|"AWS_PROXY"| LPost

    EBBlue & EBGreen -->|"NFS :2049"| EFS
    EBBlue & EBGreen -->|"TCP :3306"| RDS
    LGet & LPost -->|"TCP :3306"| RDS

    EBBlue & EBGreen -.->|"Read Secret"| Secrets
    LGet & LPost -.->|"Read Secret"| Secrets

    EBBlue & EBGreen -.->|"Via Gateway Endpoint"| VPCE_S3 --> S3App
    LGet & LPost -.->|"Via Gateway Endpoint"| VPCE_S3 --> S3App
    EBBlue & EBGreen -.->|"Via Gateway Endpoint"| VPCE_DDB --> DDB
    LGet & LPost -.->|"Via Gateway Endpoint"| VPCE_DDB --> DDB

    PRIV -.->|"Outbound Internet"| NAT --> IGW
    GitHub -->|"Auto Build"| Amplify
    GitHub -->|"Upload ZIP & Deploy EB"| S3Deploy
    ALB -.->|"Access Logs"| S3Deploy
    APIGW & LGet & LPost & EBBlue & EBGreen -.->|"Logs & Traces"| CW
```

### B. Alur Blue/Green Traffic Switching

```mermaid
flowchart LR
    Client(["Client HTTP :80"]) --> ALB["ALB Listener :80"]
    ALB -->|"Rule Priority 100\nPath: /api/*"| Redirect["301 Redirect ke API Gateway"]
    ALB -->|"Default Action\n(Weighted Target Groups)"| Switch{"active_color"}
    Switch -->|"active_color = blue\nBlue: 100 | Green: 0"| TGBlue["Target Group BLUE\n-> ASG koperasi-blue"]
    Switch -->|"active_color = green\nBlue: 0 | Green: 100"| TGGreen["Target Group GREEN\n-> ASG koperasi-green"]
```

---

## 2. Panduan Pembuatan Melalui AWS Management Console

Urutan pembuatan berikut disusun berdasarkan dependensi resource agar tidak terjadi error referensi saat konfigurasi di Console. Pastikan region di kanan atas Console diset ke **Asia Pacific (Singapore) `ap-southeast-1`**.

---

### Langkah 1: VPC & Networking (`vpc.tf`)

1. Buka layanan **VPC** -> **Your VPCs** -> **Create VPC**:
   - Pilih **VPC only**.
   - **Name tag**: `koperasi-merah-putih-prod-vpc`
   - **IPv4 CIDR block**: `10.0.0.0/16`
   - Klik **Create VPC**, lalu buka **Actions -> Edit VPC settings** dan centang **Enable DNS hostnames** serta **Enable DNS resolution**.
2. **Internet Gateway**:
   - Buka **Internet gateways** -> **Create internet gateway** -> Nama: `koperasi-merah-putih-prod-igw`.
   - Klik **Actions -> Attach to VPC** -> pilih VPC di atas.
3. **Subnets** (Buka **Subnets -> Create subnet**, buat 4 subnet):
   - `koperasi-merah-putih-prod-public-subnet-1`: AZ `ap-southeast-1a`, CIDR `10.0.1.0/24`
   - `koperasi-merah-putih-prod-public-subnet-2`: AZ `ap-southeast-1b`, CIDR `10.0.2.0/24`
   - `koperasi-merah-putih-prod-private-subnet-1`: AZ `ap-southeast-1a`, CIDR `10.0.11.0/24`
   - `koperasi-merah-putih-prod-private-subnet-2`: AZ `ap-southeast-1b`, CIDR `10.0.12.0/24`
   - Untuk kedua **Public Subnet**, pilih subnet -> **Actions -> Edit subnet settings** -> centang **Enable auto-assign public IPv4 address**.
4. **NAT Gateway**:
   - Buka **NAT gateways** -> **Create NAT gateway**.
   - Nama: `koperasi-merah-putih-prod-nat-gw`, Subnet: `public-subnet-1`, Connectivity type: **Public**.
   - Klik **Allocate Elastic IP**, lalu **Create NAT gateway**.
5. **Route Tables**:
   - **Public RT** (`koperasi-merah-putih-prod-public-rt`): Edit routes -> tambahkan `0.0.0.0/0` target **Internet Gateway** (`igw`). Di tab **Subnet associations**, kaitkan `public-subnet-1` dan `public-subnet-2`.
   - **Private RT** (`koperasi-merah-putih-prod-private-rt`): Edit routes -> tambahkan `0.0.0.0/0` target **NAT Gateway** (`nat-gw`). Di tab **Subnet associations**, kaitkan `private-subnet-1` dan `private-subnet-2`.
6. **VPC Endpoints** (Gratis untuk Gateway type):
   - Buka **Endpoints** -> **Create endpoint**.
   - **Endpoint 1 (S3)**: Service `com.amazonaws.ap-southeast-1.s3` (Type: **Gateway**), pilih VPC, centang kedua route table (`public-rt` & `private-rt`).
   - **Endpoint 2 (DynamoDB)**: Service `com.amazonaws.ap-southeast-1.dynamodb` (Type: **Gateway**), pilih VPC, centang kedua route table (`public-rt` & `private-rt`).

---

### Langkah 2: Security Groups (`security_groups.tf`)

Buka **VPC -> Security Groups -> Create security group** pada VPC `koperasi-merah-putih-prod-vpc` (biarkan Outbound default: All traffic `0.0.0.0/0`):

| Nama Security Group | Inbound Rules (Type / Port / Source) |
| :--- | :--- |
| `koperasi-merah-putih-prod-alb-sg` | HTTP (80) & HTTPS (443) dari `0.0.0.0/0` |
| `koperasi-merah-putih-prod-eb-sg` | TCP `80` & TCP `8080` dari `koperasi-merah-putih-prod-alb-sg` |
| `koperasi-merah-putih-prod-lambda-sg` | *Tidak perlu inbound rule* |
| `koperasi-merah-putih-prod-rds-sg` | MySQL/Aurora (`3306`) dari `eb-sg` dan `lambda-sg` |
| `koperasi-merah-putih-prod-efs-sg` | NFS (`2049`) dari `eb-sg` |

---

### Langkah 3: S3 Buckets (`s3.tf`)

Buka layanan **S3 -> Create bucket** di `ap-southeast-1`:

1. **Deployment Bucket** (mis. `koperasi-merah-putih-prod-deploy-<unik>`):
   - **Block Public Access**: Centang semua (Block all public access).
   - **Bucket Versioning**: **Enable**.
   - **Encryption**: SSE-S3 (`AES256`).
   - Setelah dibuat, masuk ke tab **Management -> Create lifecycle rule** (`cleanup-old-versions`): hapus noncurrent versions setelah **30 hari** dan aktifkan *Delete expired object delete markers*.
   - Masuk ke tab **Permissions -> Bucket policy**, tambahkan policy agar ALB (`114774131450` untuk `ap-southeast-1`) dapat melakukan `s3:PutObject` ke `arn:aws:s3:::<nama-deployment-bucket>/alb-logs/*`.
2. **Application Storage Bucket** (mis. `koperasi-merah-putih-prod-storage-<unik>`):
   - **Block Public Access**: Centang semua, **Versioning**: Enable, **Encryption**: SSE-S3 (`AES256`).
   - Tab **Permissions -> Cross-origin resource sharing (CORS)**: izinkan method `GET, PUT, POST, DELETE, HEAD`, `AllowedOrigins: ["*"]`, `AllowedHeaders: ["*"]`, `ExposeHeaders: ["ETag"]`, `MaxAgeSeconds: 3000`.
   - Tab **Management -> Lifecycle rule** (`transition-to-ia`): Transisi ke **Standard-IA** setelah **30 hari**, dan **Expiration** setelah **365 hari**.

---

### Langkah 4: Amazon EFS (`efs.tf`)

1. Buka layanan **EFS -> Create file system -> Customize**:
   - Name: `koperasi-merah-putih-prod-efs`
   - VPC: `koperasi-merah-putih-prod-vpc`
   - Performance mode: **General Purpose**, Throughput mode: **Bursting**, aktifkan **Encryption at rest**, aktifkan **Automatic backups**.
   - Lifecycle management: Transition into IA **30 days since last access**, Transition out of IA **On first access**.
2. Di halaman **Network access**, pilih kedua **Private Subnet** (`private-subnet-1` & `private-subnet-2`) dan pasangkan Security Group `koperasi-merah-putih-prod-efs-sg`.
3. Setelah dibuat, buka tab **Access points -> Create access point** untuk membuat 2 access point:
   - App: Path `/app-data`, POSIX User/Group ID `1000`/`1000`, Permissions `755`.
   - Uploads: Path `/uploads`, POSIX User/Group ID `1000`/`1000`, Permissions `777`.

---

### Langkah 5: Amazon RDS MySQL & Secrets Manager (`rds.tf` & `iam.tf`)

1. Buka **RDS -> Subnet groups -> Create DB subnet group**:
   - Name: `koperasi-merah-putih-prod-db-subnet-group`, VPC: `koperasi-merah-putih-prod-vpc`, pilih `private-subnet-1` & `private-subnet-2`.
2. Buka **RDS -> Parameter groups -> Create parameter group**:
   - Family: `mysql8.0`, Name: `koperasi-merah-putih-prod-db-params`.
   - Edit parameter: `character_set_server=utf8mb4`, `character_set_client=utf8mb4`, `collation_server=utf8mb4_unicode_ci`, `max_connections=100`.
3. Buka **RDS -> Databases -> Create database**:
   - Engine: **MySQL 8.0**, Template: **Free tier** (`db.t3.micro`).
   - DB instance identifier: `koperasi-merah-putih-prod-db`.
   - Master username: `admin` + password (min. 8 karakter).
   - Storage: **20 GiB gp2**, matikan *Storage autoscaling*, aktifkan *Storage encryption*.
   - Connectivity: pilih VPC Anda, Subnet group di atas, **Public access: No**, VPC Security Group: `koperasi-merah-putih-prod-rds-sg`.
   - Additional configuration: Initial database name `gbappdb`, Parameter group `koperasi-merah-putih-prod-db-params`, Backup retention `1 day`, matikan Enhanced Monitoring & Performance Insights.
4. *(Opsional)* Buka **CloudWatch -> Alarms -> Create alarm** untuk metrik `AWS/RDS` (`CPUUtilization > 80%` dan `FreeStorageSpace < 2000000000` bytes).
5. Buka **Secrets Manager -> Store a new secret**:
   - Pilih **Credentials for Amazon RDS database** (atau *Other type of secret* dengan key/value: `username`, `password`, `host`, `port`, `dbname`).
   - Secret name: `koperasi-merah-putih-prod-db-credentials`.

---

### Langkah 6: Amazon DynamoDB (`dynamodb.tf`)

Buka **DynamoDB -> Tables -> Create table** dengan mode kapasitas **On-demand (`PAY_PER_REQUEST`)**, enkripsi **Owned by Amazon DynamoDB**, serta aktifkan **Point-in-time recovery (PITR)** dan **TTL** (attribute: `expire_at`) setelah tabel selesai dibuat:

1. **Tabel `koperasi-merah-putih-prod-app-logs`**:
   - Partition key: `service_id` (String), Sort key: `timestamp` (String).
   - Tab **Indexes -> Create index**:
     - `log-level-index`: PK `log_level` (S), SK `timestamp` (S), Projection `All`.
     - `request-id-index`: PK `request_id` (S), SK `timestamp` (S), Projection `Include` (`service_id`, `log_level`, `message`).
2. **Tabel `koperasi-merah-putih-prod-api-requests`**:
   - Partition key: `request_id` (S), Sort key: `timestamp` (S).
   - GSI:
     - `endpoint-index`: PK `endpoint` (S), SK `timestamp` (S), Projection `All`.
     - `status-code-index`: PK `status_code` (S), SK `timestamp` (S), Projection `Include` (`request_id`, `endpoint`, `duration_ms`).
3. **Tabel `koperasi-merah-putih-prod-deployments`**:
   - Partition key: `deployment_id` (S), Sort key: `timestamp` (S).
   - GSI:
     - `color-index`: PK `color` (S), SK `timestamp` (S), Projection `All`.

---

### Langkah 7: IAM Roles & Policies (`iam.tf`)

Buka **IAM -> Roles -> Create role**:

1. **`koperasi-merah-putih-prod-eb-instance-role`** (Trusted entity: **EC2**):
   - Attach managed policies: `AWSElasticBeanstalkWebTier`, `AWSElasticBeanstalkMulticontainerDocker`, `AWSElasticBeanstalkWorkerTier`, `AmazonSSMManagedInstanceCore`.
   - Tambahkan inline policy untuk akses S3 (`app_storage` & `deployment`), DynamoDB (`app-logs`), CloudWatch Logs, dan `cloudwatch:PutMetricData`.
2. **`koperasi-merah-putih-prod-eb-service-role`** (Trusted entity: **Elastic Beanstalk**):
   - Attach: `AWSElasticBeanstalkService`, `AWSElasticBeanstalkEnhancedHealth`, `AWSElasticBeanstalkManagedUpdatesCustomerRolePolicy`.
3. **`koperasi-merah-putih-prod-lambda-role`** (Trusted entity: **Lambda**):
   - Tambahkan policy untuk: CloudWatch Logs, DynamoDB (`app-logs` + index), S3 (`app_storage`), EC2 ENI (`Create/Describe/DeleteNetworkInterface`), RDS Data API, dan `secretsmanager:GetSecretValue` pada secret RDS.
4. **`koperasi-merah-putih-prod-api-gw-logging-role`** (Trusted entity: **API Gateway**):
   - Attach: `AmazonAPIGatewayPushToCloudWatchLogs`.
5. **`koperasi-merah-putih-prod-github-actions-role`** (Trusted entity: **Web identity** -> `token.actions.githubusercontent.com`, Audience `sts.amazonaws.com`):
   - Tambahkan policy untuk S3 deployment bucket, Elastic Beanstalk (`CreateApplicationVersion`, `UpdateEnvironment`, `Describe*`), dan `ec2:Describe*`.

---

### Langkah 8: Application Load Balancer & Target Groups (`alb.tf`)

1. Buka **EC2 -> Target Groups -> Create target group** (buat 2 Target Group):
   - Target type: **Instances**, Protocol/Port: **HTTP 80**, VPC: `koperasi-merah-putih-prod-vpc`.
   - Health check path: `/health`, Matcher: `200`, Interval: `30s`, Timeout: `5s`, Healthy: `2`, Unhealthy: `3`.
   - Nama: `koperasi-merah-putih-prod-blue` dan `koperasi-merah-putih-prod-green`. (Set Deregistration delay menjadi `30s` di tab Attributes).
2. Buka **EC2 -> Load Balancers -> Create load balancer -> Application Load Balancer**:
   - Name: `koperasi-merah-putih-prod-alb`, Scheme: **Internet-facing**, VPC: `koperasi-merah-putih-prod-vpc`, Subnets: `public-subnet-1` & `public-subnet-2`, Security Group: `alb-sg`.
   - Listener **HTTP :80** -> Default action: **Forward to target groups**:
     - Tambahkan `blue` (Weight `100`) dan `green` (Weight `0`).
   - Di tab **Attributes**, aktifkan **Access logs** ke S3 Deployment Bucket dengan prefix `alb-logs`.
   - Buka Listener HTTP:80 -> **Manage rules -> Add rule** (Priority `100`):
     - Condition: **Path** is `/api/*`.
     - Action: **Redirect to URL** -> `HTTPS`, Host `<api-gateway-id>.execute-api.ap-southeast-1.amazonaws.com`, Port `443`, Status code `301`. *(Tambahkan setelah API Gateway dibuat di Langkah 11)*.

---

### Langkah 9: Elastic Beanstalk Blue/Green (`elastic_beanstalk.tf`)

1. Buka **Elastic Beanstalk -> Create application**:
   - Name: `koperasi-merah-putih-prod-app`.
2. Buat 2 Environment di dalam aplikasi tersebut (**`koperasi-blue`** dan **`koperasi-green`**):
   - Environment tier: **Web server environment**, Platform: **Node.js 20 running on 64bit Amazon Linux 2023**.
   - Application code: upload bundle ZIP dari `app-bundle/` (atau S3 deployment bucket).
   - **Configure service access**: pilih `eb-service-role` dan EC2 instance profile `eb-instance-role`.
   - **Networking**: pilih VPC Anda, matikan *Public IP address*, Instance subnets: `private-subnet-1` & `private-subnet-2`, Load balancer subnets: `public-subnet-1` & `public-subnet-2`.
   - **Instance traffic and scaling**: Auto Scaling Min `1`, Max `1`, Instance type `t3.micro`, Security Group: `eb-sg`.
   - **Load balancer**: pilih **Application Load Balancer** -> **Shared load balancer** -> pilih `koperasi-merah-putih-prod-alb`.
   - **Updates, monitoring, and logging**: aktifkan Enhanced health, CloudWatch Logs streaming (retention 7 days), Deployment policy **Rolling** (50%), dan tambahkan Environment Properties: `NODE_ENV=prod`, `AWS_REGION=ap-southeast-1`, `S3_BUCKET`, `DYNAMODB_LOG_TABLE`, `DB_SECRET_ARN`, `API_GATEWAY_URL`, `EFS_ID`, `DEPLOYMENT_COLOR` (`blue` / `green`).
3. Buka **EC2 -> Auto Scaling Groups**, pilih ASG milik `koperasi-blue` dan `koperasi-green`, lalu pada bagian **Load balancing**, lampirkan masing-masing ke Target Group `blue` dan `green` yang dibuat di Langkah 8.

---

### Langkah 10: AWS Lambda & Layer (`lambda.tf`)

1. Buka **Lambda -> Layers -> Create layer**:
   - Name: `koperasi-merah-putih-prod-shared-utils`, upload ZIP folder `lambda/layer`, Compatible runtime: **Node.js 20.x**.
2. Buka **Lambda -> Functions -> Create function** (buat 2 fungsi: `koperasi-merah-putih-prod-api-get` dan `koperasi-merah-putih-prod-api-post`):
   - Runtime: **Node.js 20.x**, Execution role: `koperasi-merah-putih-prod-lambda-role`.
   - Upload ZIP masing-masing (`lambda/get-handler` dan `lambda/post-handler`), tambahkan Layer `shared-utils`.
   - **Configuration -> General configuration**: Memory `128 MB`, Timeout `30 sec`.
   - **Configuration -> VPC**: pilih VPC Anda, `private-subnet-1` & `private-subnet-2`, Security Group `lambda-sg`.
   - **Configuration -> Monitoring and operations tools**: aktifkan **AWS X-Ray active tracing**.
   - **Configuration -> Environment variables**: `NODE_ENV=prod`, `AWS_REGION_NAME=ap-southeast-1`, `DB_SECRET_ARN`, `DYNAMODB_LOG_TABLE`, `DYNAMODB_API_TABLE`, `S3_BUCKET`, `FUNCTION_TYPE` (`GET`/`POST`), `LOG_LEVEL=INFO`, `LOG_TTL_DAYS=30`.
   - **Aliases -> Create alias**: nama `live` mengarah ke `$LATEST`.

---

### Langkah 11: API Gateway (`api_gateway.tf`)

1. Buka **API Gateway -> Create API -> REST API (Build)**:
   - API name: `koperasi-merah-putih-prod-api`, Endpoint Type: **Regional**.
2. Buat Resources & Methods berikut:
   - `/items`:
     - `GET` -> Integration type **Lambda Function** (centang **Use Lambda Proxy integration**) -> `koperasi-merah-putih-prod-api-get`.
     - `POST` -> Lambda Proxy -> `koperasi-merah-putih-prod-api-post`.
     - `OPTIONS` -> **Enable CORS** (atau Mock integration dengan header `Access-Control-Allow-Origin: '*'`).
   - `/items/{id}`:
     - `GET` -> Lambda Proxy -> `api-get`.
     - `PUT` & `DELETE` -> Lambda Proxy -> `api-post`.
   - `/health`:
     - `GET` -> Integration type **Mock**, Mapping template `{"statusCode": 200}`, Integration response `{"status":"healthy","service":"koperasi-merah-putih"}`.
     - `OPTIONS` -> Enable CORS.
3. Klik **Deploy API** -> Stage name: `prod`.
4. Di menu **Stages -> prod**:
   - Tab **Logs/Tracing**: aktifkan **CloudWatch Logs** (`INFO`), **Custom Access Logging** ke Log Group `/aws/api-gateway/koperasi-merah-putih-prod`, dan centang **Enable X-Ray Tracing**.
   - Tab **Throttling**: Rate `1000` req/sec, Burst `500`.
5. Buka **Usage Plans -> Create**:
   - Name: `koperasi-merah-putih-prod-usage-plan`, Rate `1000`, Burst `500`, Quota `1000000` requests per **Month**, kaitkan dengan stage `prod`.
6. Kembali ke **ALB Listener Rule** (Langkah 8) untuk memasukkan hostname API Gateway ke rule `/api/*`.

---

### Langkah 12: AWS Amplify Frontend (`amplify.tf`)

1. Buka **AWS Amplify -> Create new app -> Host web app -> GitHub**.
2. Pilih repositori dan branch `main`.
3. Pada **Build settings**, sesuaikan `amplify.yml` agar men-deploy file statis (`index.html` dan `aws-koperasimerahputih.html` dengan `baseDirectory: .`).
4. Tambahkan **Environment variables**: `VITE_API_URL` (Invoke URL API Gateway stage `prod`), `VITE_APP_NAME=koperasi-merah-putih`, `VITE_ENV=prod`, `AMPLIFY_DIFF_DEPLOY=false`, dan `DEPLOYMENT_COLOR=blue`.
5. Setelah deploy, masuk ke **Hosting -> Rewrites and redirects**, tambahkan rule SPA (`/<*>` -> `/index.html` status `404-200`) dan aktifkan **Pull request previews** di **Branch settings**.

---

### Langkah 13: Cara Melakukan Blue/Green Switch di AWS Console

Untuk memindahkan trafik produksi dari **BLUE** ke **GREEN** (atau rollback) tanpa downtime:
1. Buka **EC2 -> Load Balancers -> `koperasi-merah-putih-prod-alb`**.
2. Buka tab **Listeners and rules**, klik listener **HTTP:80** -> **Edit default action** (atau rule default).
3. Ubah bobot (Weight) pada **Forward to target groups**:
   - Untuk switch ke GREEN: `blue` = **`0`**, `green` = **`100`**.
   - Untuk rollback ke BLUE: `blue` = **`100`**, `green` = **`0`**.
4. Klik **Save changes**. Pastikan sebelumnya status Target Group tujuan sudah **Healthy** pada endpoint `/health`.
