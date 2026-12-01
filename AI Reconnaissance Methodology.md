# AI Reconnaissance Methodology

## Phase 1: Passive Reconnaissance

Before you touch the target network, see what is already publicly visible.

Search Shodan, Censys, and FOFA for AI service banners on the organisation's IP ranges.
The dorks from Task 2 work here:
* `port:5000 "MLflow"`,
* `port:8888 title:"Home Page - Select or create a notebook"`,
* `http.title:"Ray Dashboard"`.

Search GitHub for leaked credentials.
* `filename:.env MLFLOW_TRACKING_URI`,
* `filename:.env HF_TOKEN`,
* `filename:config.json model_name site:github.com`.

Check DockerHub and GitHub Container Registry for organisation-named ML images. Public container images frequently contain hardcoded configurations. Look at job postings. A listing for an "MLflow Administrator" or "Kubeflow Platform Engineer" tells you exactly what is deployed.

## Phase 2: Active Scanning

Target the AI-specific ports from the Task 2 reference table:

`nmap -p 5000,6333,8000,8001,8002,8080,8265,8500,8501,8888,9000,11434,19530 -sV --script=http-title,http-headers <target>`

That single command covers most ML serving components.
* Pay attention to gRPC services on ports 8001 and 8500 that Nmap may report as generic.
* Follow up with grpcurl for anything that looks like gRPC.
* Check for Prometheus metrics endpoints (`/metrics`) on every discovered service.
* These are often on separate ports (8002 for Triton, 8082 for TorchServe) and leak deployment topology.

## Phase 3: API Fingerprinting

Run ffuf or feroxbuster with an AI-specific wordlist against every discovered HTTP service. Your wordlist should include:
```
/v1/models
/v2/models
/v2/health/ready
/api/2.0/mlflow/experiments/list
/api/2.0/mlflow/registered-models/list
/pipeline/apis/v1beta1/pipelines
/api/serve/deployments/
/v1/schema
/v1/meta
/api/kernels
/api/contents
/openapi.json
/docs
/graphql
/metrics
/api/tags
/api/show
/collections
/healthz
/ping
```

## Phase 4: Metadata Extraction

For every confirmed AI service, run the enumeration chain from Task 4.

* On MLflow: Experiments, registered models, model versions (with artifact URIs and user IDs), training runs, and artifact listings. Five API calls that map the entire ML portfolio.
* On Triton or TF Serving: Model config endpoints for tensor specs and framework identification.
* On vector databases: Schema and collection endpoints for data type and embedding model identification.
* On Jupyter: Kernel listings and notebook cell contents for cleartext credentials.
