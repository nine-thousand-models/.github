# 🚀 Nine Thousand Models

### MLOps Workflows for Training, Deploying, and Managing 9000+ Models!  

![9000-models](https://upload.wikimedia.org/wikipedia/en/9/9f/Over_9000%21.png)

## 📂 Repository Overview

| Repository | Purpose |
|------------|---------|
| **[nine-thousand-models](https://github.com/nine-thousand-models/nine-thousand-models)** | 🤖 Model configuration definitions |
| **[nine-thousand-data](https://github.com/nine-thousand-models/nine-thousand-data)** | 📊 Data versioning & management |
| **[nine-thousand-pipeline](https://github.com/nine-thousand-models/nine-thousand-pipeline)** | 🔄 CI/CD orchestration engine |
| **[nine-thousand-kfp](https://github.com/nine-thousand-models/nine-thousand-kfp)** | 🧠 ML training pipelines |
| **[nine-thousand-models-gitops](https://github.com/nine-thousand-models/nine-thousand-models-gitops)** | 🚢 Deployment configurations |

## 🏗️ Architecture Flows

Our platform supports intelligent, event-driven workflows:

### 1️⃣ Pipeline Deployment

**When**: KFP version file changes → **Result**: New Kubeflow PipelineVersion CR

![Pipeline CD workflow](images/image.png)

### 2️⃣ Continuous Training  

**When**: Model configs change → **Result**: Automated model training (on a specific training pipeline version) & deployment

![Continuous Training workflow](images/image-1.png)
![Continuous Training workflow](images/image-1.png)

### 3️⃣ Model Updates

**When**: Direct Model JSON updates → **Result**: Selective model retraining

![Model Change workflow](images/image-2.png)

### 4️⃣ Data-Driven Retraining

**When**: S3 data changes → **Result**: Automatic data versioning and affected (selective) model retraining

![Data Change workflow](images/image-3.png)

## ✨ Key Features

- 🎯 **Smart Retraining** - Only retrain models that have had config or data update
- 🔒 **Security First** - Model scanning, image signing, SBOM generation
- 📦 **ModelCar Containers** - Standardized model deployment packages
- 🔄 **GitOps** - Automated test deployment + manual production approval
- 📊 **Data Lineage** - Complete traceability with DVC and ModelRegistry versioning
- ⚡ **Event-Driven** - S3 and GitHub webhooks trigger intelligent workflows
