# RoboShop Catalogue — Automated API & Integration Test Suite

Automated **Post-Deployment Verification (Smoke & Integration Testing)** suite for the **RoboShop Catalogue Microservice** running on **Amazon EKS (Kubernetes)**.

Built with **Python 3, Pytest, and Requests**, this test suite validates live microservice pod endpoints, database connectivity, data integrity, and API contracts immediately after deployment in the CI/CD lifecycle.

---

## 🏗️ Architecture & Continuous Testing Flow

```mermaid
flowchart TD
    A["Continuous Deployment Stage<br/>(Helm Upgrade on EKS)"] --> B["Trigger Integration Test Pipeline"]
    B --> C["Jenkins Agent (roboshop)"]
    
    subgraph K8sDiscovery ["Dynamic Pod Discovery"]
        C --> D["kubectl get pod -l component=catalogue -n roboshop-dev"]
        D --> E["Extract Pod IP Address<br/>env.CATALOGUE_URL = http://POD_IP:8080"]
    end

    subgraph TestExecution ["Pytest Test Execution"]
        E --> F["Install Python Dependencies<br/>(pip install -r requirements.txt)"]
        F --> G["Execute Test Suite<br/>(pytest tests/ -v --html=report.html)"]
        
        subgraph TestCases ["Automated Test Scenarios"]
            G --> T1["GET /health (Liveness & MongoDB Check)"]
            G --> T2["GET /products (Catalog List Validation)"]
            G --> T3["GET /categories (Taxonomy Verification)"]
            G --> T4["GET /product/{sku} (Dynamic SKU Lookup)"]
            G --> T5["GET /product/INVALID (404 Negative Testing)"]
            G --> T6["GET /products/{category} (Category Filtering)"]
            G --> T7["GET /search/{query} (Catalog Search)"]
        end
    end

    TestCases --> H{"All Tests Passed?"}
    H -->|Yes| I["Archive report.html Artifact<br/>Pipeline Success"]
    H -->|No| J["Pipeline Failure<br/>Alert On-Call / Block Release"]
    I --> K["Post Actions: cleanWs()<br/>(Deferred Workspace Wipeout)"]
    J --> K
```

---

## 🎯 Purpose & Role in DevSecOps Pipeline

In enterprise Kubernetes architectures, continuous deployment is incomplete without automated verification:
1. **Dynamic Service Discovery**: Rather than relying on external Ingress or hardcoded internal DNS, the pipeline dynamically queries Kubernetes via `kubectl` to discover the live running Pod IP in the cluster namespace (`roboshop-dev`).
2. **Shift-Right Verification**: Validates that newly deployed pods are not just in `Running` state, but are actively responding to HTTP requests and correctly communicating with the underlying MongoDB database.
3. **Automated Quality Gate**: Produces a self-contained HTML test execution report (`report.html`) and fails the pipeline if any contract or health check is broken.

---

## 🧪 Test Suite Scenarios (`tests/test_catalogue.py`)

The test suite covers both positive flows and edge-case negative assertions against the Catalogue REST API:

| Test Case | Endpoint | Verification Criteria |
| :--- | :--- | :--- |
| `test_health_returns_ok` | `GET /health` | Validates HTTP 200 status and JSON response body `{"app": "OK"}` (verifies MongoDB connectivity). |
| `test_products_returns_list` | `GET /products` | Asserts HTTP 200 and confirms the response is a non-empty list of products. |
| `test_categories_returns_list` | `GET /categories` | Asserts HTTP 200 and confirms valid product categories exist in the database. |
| `test_product_by_sku` | `GET /product/{sku}` | Dynamically fetches a product SKU from the catalog and asserts exact data matching on SKU query. |
| `test_product_invalid_sku_returns_404` | `GET /product/INVALID-SKU-000` | **Negative Testing**: Asserts HTTP 404 response when querying a non-existent product SKU. |
| `test_products_by_category` | `GET /products/{category}` | Asserts that every product returned by category filter actually belongs to that category. |
| `test_search_returns_results` | `GET /search/{query}` | Verifies catalog full-text search capability and returns matching item arrays. |

---

## 📋 CI/CD Pipeline Implementation (`Jenkinsfile`)

The pipeline runs on dedicated distributed build agents with access to the Kubernetes cluster:

```groovy
pipeline {
    agent {
        node {
            label 'roboshop'
        }
    }
    environment {
        NAMESPACE = "roboshop-dev"
    }
    options {
        timeout(time: 15, unit: 'MINUTES')
    }
    stages {
        stage('Resolve Catalogue URL') {
            steps {
                script {
                    // Dynamically retrieve the Pod IP from Kubernetes
                    def podIP = sh(
                        script: "kubectl get pod -l component=catalogue -n ${NAMESPACE} -o jsonpath='{.items[0].status.podIP}'",
                        returnStdout: true
                    ).trim()

                    if (!podIP) {
                        error("No running catalogue pod found in namespace '${NAMESPACE}'.")
                    }
                    env.CATALOGUE_URL = "http://${podIP}:8080"
                    echo "Catalogue URL: ${env.CATALOGUE_URL}"
                }
            }
        }

        stage('Install Python Dependencies') {
            steps {
                sh 'pip3 install -r requirements.txt --quiet'
            }
        }

        stage('Run Catalogue Tests') {
            steps {
                sh """
                    pytest tests/ \
                        -v \
                        --html=report.html \
                        --self-contained-html \
                        -p no:warnings
                """
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'report.html', allowEmptyArchive: true
            cleanWs()
        }
        success {
            echo "All catalogue tests passed."
        }
        failure {
            echo "One or more catalogue tests failed — check the HTML report above."
        }
    }
}
```

---

## 💻 Running Tests Locally

### Prerequisites
- Python 3.9+
- `pip` package manager
- Access to a running Catalogue microservice (local or remote)

### Setup & Execution:
```bash
# 1. Clone repository
git clone https://github.com/SriRamCharanKolla/catalogue-tests.git
cd catalogue-tests

# 2. Create and activate a Python virtual environment
python3 -m venv venv
source venv/bin/activate

# 3. Install required dependencies
pip install -r requirements.txt

# 4. Set the target microservice endpoint
export CATALOGUE_URL="http://localhost:8080"
# OR point to your remote/EKS endpoint:
# export CATALOGUE_URL="http://catalogue.aitechapp.fun:8080"

# 5. Run the test suite with verbose output and HTML reporting
pytest tests/ -v --html=report.html --self-contained-html
```

### Viewing the Report:
Open `report.html` in any web browser to view detailed test timing, assertion passes/failures, and runtime logs.

---

## 📦 Project Structure

```
catalogue-tests/
├── conftest.py           # Pytest session fixtures and CATALOGUE_URL environment handling
├── requirements.txt      # Python dependencies (pytest, pytest-html, requests, selenium)
├── Jenkinsfile           # Dynamic EKS Pod IP discovery & test execution pipeline
├── tests/
│   └── test_catalogue.py # API integration tests (health, products, categories, SKU lookup, search)
└── README.md             # Project documentation
```

---

## 🛠️ Tech Stack & Tools

- **Language**: Python 3.x
- **Testing Framework**: Pytest `8.1.1`
- **HTTP Client**: Requests `2.31.0`
- **Reporting Engine**: `pytest-html` `4.1.1` (Standalone self-contained HTML reports)
- **Container Orchestration**: Kubernetes (EKS v1.35) via `kubectl`
- **CI/CD Platform**: Jenkins Declarative Pipeline with `archiveArtifacts` and `cleanWs`
