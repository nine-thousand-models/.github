# 🚀 Nine Thousand Models - MLOps Workflow

## 📋 Complete MLOps Pipeline Architecture

This shows the actual Tekton pipeline flows across all nine-thousand repositories.

## 🔄 Flow 1: KFP Pipeline Deployment
**Trigger**: Changes to nine-thousand-kfp repository

```mermaid
graph TD
    KFP[📊 nine-thousand-kfp<br/>Pipeline Code] -->|GitHub webhook| FANOUT[🔄 kfp-deploy-fan-out-pipeline<br/>nine-thousand-pipeline]
    FANOUT -->|For each changed folder| DEPLOY[📦 kfp-deploy-pipeline<br/>nine-thousand-pipeline]
    
    DEPLOY -->|1. Clones repo| CLONE[📁 Git Clone<br/>Pipeline Source]
    DEPLOY -->|2. Checks version| VERSION_CHECK[📋 check-pipeline-version<br/>Read version file]
    DEPLOY -->|3. Compiles Python| COMPILE[⚙️ compile-kfp-pipeline<br/>Generate YAML]
    DEPLOY -->|4. Creates CR| PIPELINE_CR[📄 create-pipeline-version-cr<br/>PipelineVersion Resource]
    
    PIPELINE_CR -->|Deploys to| KUBEFLOW[🧠 Kubeflow Platform<br/>Pipeline Available for Execution]
    
    style KFP fill:#e8f5e8
    style FANOUT fill:#fff3e0
    style DEPLOY fill:#fff3e0
    style CLONE fill:#f1f8e9
    style VERSION_CHECK fill:#e1f5fe
    style COMPILE fill:#e8f5e8
    style PIPELINE_CR fill:#f3e5f5
    style KUBEFLOW fill:#e1f5fe
```

## 🔄 Flow 2: Data Versioning & Model Updates
**Trigger**: Raw data changes in S3

```mermaid
graph TD
    S3_RAW[☁️ S3 Raw Data<br/>New/Updated Files] -->|S3 Event| DVC_PIPELINE[🔄 s3-dvc-pipeline<br/>nine-thousand-pipeline]
    
    DVC_PIPELINE -->|Clones| DATA_REPO[📊 nine-thousand-data<br/>DVC Repository]
    DVC_PIPELINE -->|Clones| MODEL_REPO[🤖 nine-thousand-models<br/>Model JSONs]
    
    DVC_PIPELINE -->|Runs| DVC_TASK[📋 dvc-data-versioning-task]
    DVC_TASK -->|1. Versions data with DVC| S3_DVC[☁️ S3 DVC Cache]
    DVC_TASK -->|2. Updates model JSONs<br/>with new DVC hashes| MODEL_REPO
    DVC_TASK -->|3. Commits changes| MODEL_REPO
    
    style S3_RAW fill:#f1f8e9
    style DVC_PIPELINE fill:#fff3e0
    style DATA_REPO fill:#f1f8e9
    style MODEL_REPO fill:#f3e5f5
    style DVC_TASK fill:#e8f5e8
    style S3_DVC fill:#f1f8e9
```

## 🔄 Flow 3: Model Training (Two Triggers)

### 3A: Direct Model JSON Changes
```mermaid
graph LR
    MODEL_CHANGE[🤖 nine-thousand-models<br/>Model JSON Updated] -->|GitHub webhook| FANOUT_MODEL[🔄 fan-out-github-trigger<br/>nine-thousand-pipeline]
    FANOUT_MODEL -->|For each changed model| TRAINING[🧠 ct-pipeline<br/>Model Training]
```

### 3B: Data-Driven Model Retraining  
```mermaid
graph LR
    S3_DATA_CHANGE[☁️ S3 Data Change] -->|S3 Event| RETRAIN_PIPELINE[🔄 s3-model-retrain-pipeline<br/>nine-thousand-pipeline]
    RETRAIN_PIPELINE -->|Analyzes dependencies| LOOKUP[📋 s3-model-lookup-task]
    LOOKUP -->|For each affected model| TRAINING[🧠 ct-pipeline<br/>Model Training]
```

## 🔄 Flow 4: Model Training & Deployment
**Triggered by**: Flow 3A or 3B

```mermaid
graph TD
    TRAINING[🧠 ct-pipeline<br/>Model Training] -->|1. Clones config| CONFIG[📁 Model Config]
    TRAINING -->|2. Executes| KFP_RUN[🔬 nine-thousand-kfp<br/>Data Science Pipeline]
    
    KFP_RUN -->|3. Trains model| ARTIFACTS[🎯 Model Artifacts]
    ARTIFACTS -->|4. Returns to| TRAINING
    
    TRAINING -->|5. Scans model| SECURITY[🔒 Model Security Scan]
    TRAINING -->|6. Builds| MODELCAR[📦 ModelCar Container]
    TRAINING -->|7. Scans image| IMG_SCAN[🔒 Image Security Scan]
    TRAINING -->|8. Signs image| IMG_SIGN[✅ Image Signing]
    TRAINING -->|9. Generates| SBOM[📋 SBOM Generation]
    
    TRAINING -->|10. Clones GitOps| GITOPS[📁 nine-thousand-models-gitops]
    TRAINING -->|11. Deploys to test| TEST_DEPLOY[🧪 Test Environment<br/>Auto-deployment]
    TRAINING -->|12. Creates PR| PROD_PR[📋 Production PR<br/>Manual approval]
    
    PROD_PR -->|After approval| PROD_DEPLOY[🏭 Production Environment]
    
    style TRAINING fill:#fff3e0
    style KFP_RUN fill:#e8f5e8
    style ARTIFACTS fill:#f1f8e9
    style MODELCAR fill:#e1f5fe
    style GITOPS fill:#f3e5f5
    style TEST_DEPLOY fill:#e1f5fe
    style PROD_DEPLOY fill:#ffebee
```

## 🏗️ Repository Integration

| Repository | Role in Pipelines |
|------------|-------------------|
| **nine-thousand-kfp** | Triggers pipeline deployment flow when code changes |
| **nine-thousand-data** | Contains DVC files updated by data versioning flow |
| **nine-thousand-models** | Contains model JSONs that trigger training & get updated by data flow |
| **nine-thousand-pipeline** | Hosts all Tekton pipelines and orchestration logic |
| **nine-thousand-models-gitops** | Updated by training flow for deployments |

## ⚡ Key Features

- **Smart Retraining**: S3 data changes automatically retrain only affected models
- **Pipeline Deployment**: KFP code changes deploy only changed pipeline folders  
- **Data Versioning**: Automatic DVC versioning keeps model configs in sync
- **Security**: Full scanning, signing, and SBOM generation for all models
- **GitOps**: Test auto-deployment + production PR workflow