> This document records the **current domain ownership, DNS hosting, certificate usage, and deployment patterns** used across CoreNovus products.
>
> It is intended to serve as a **single source of truth for domain-level management and operations**, not as a planning or roadmap document.

---

## 1. Domain Ownership

### Primary Domain

* **Domain**: `corenovus.com`
* **Registrar**: Alibaba Cloud
* **Registrant**: CoreNovus
* **Status**: Active

The domain `corenovus.com` is registered outside AWS.
DNS control is delegated to AWS Route 53.

---

## 2. DNS Hosting

* **DNS Provider**: AWS Route 53
* **Hosted Zone Type**: Public Hosted Zone
* **Zone Name**: `corenovus.com`

All active subdomains under `corenovus.com` are managed via Route 53.

---

## 3. TLS / Certificate Management

### ACM Certificate

* **Certificate Provider**: AWS Certificate Manager (ACM)
* **Certificate Scope**:

  * `corenovus.com`
  * `ainalyn.corenovus.com`
  * `console.ainalyn.corenovus.com`
  * `spatialyn.corenovus.com`

* **Validation Method**: DNS validation via Route 53
* **Usage Pattern**:

  * A single ACM wildcard certificate is reused across multiple CloudFront distributions and AWS-managed ingress services.

This approach centralizes TLS management and avoids certificate duplication across products.

---

## 4. Product Domains

### 4.1 Ainalyn

#### Ainalyn Landing Page

* **Domain**: `ainalyn.corenovus.com`
* **Purpose**: Product landing and marketing website
* **DNS Record**:

  * Route 53 alias record → CloudFront distribution
* **Hosting**:

  * AWS CloudFront
* **TLS**:

  * Shared ACM wildcard certificate
* **Infrastructure Management**:

  * CloudFront configuration is managed independently
  * Not provisioned via `ainalyn-infra`

---

#### Ainalyn Developer Console

* **Domain**: `developer.ainalyn.corenovus.com`
* **Purpose**: Developer-facing console for Ainalyn
* **DNS Record**:

  * Route 53 alias record → CloudFront distribution
* **Hosting**:

  * AWS CloudFront
* **TLS**:

  * Shared ACM wildcard certificate
* **Infrastructure Management**:

  * Frontend infrastructure is managed outside `ainalyn-infra`

---

#### Ainalyn Platform Core API

* **Domain**: `api.corenovus.com`
* **Purpose**:

  * Official public API endpoint for Platform Core
  * Sole external entry point for execution, status, and billing views
* **Exposure**: Public
* **DNS Record**:

  * Route 53 alias record → Public ingress (ALB or API Gateway)
* **Hosting**:

  * AWS-managed ingress service
* **TLS**:

  * Another ACM wildcard certificate
* **Infrastructure Management**:

  * Provisioned via CDK
  * Owned by the Platform Core infrastructure stack

---

#### Ainalyn Billing Service (Internal)

* **Service Name**: Billing Service
* **Logical Domain Identifier**: `billing.internal.corenovus.com`
* **Purpose**:

  * Internal service-to-service billing API
  * Accessed exclusively by Platform Core
* **Exposure**: Private only
* **DNS Visibility**:

  * No public DNS record
* **Networking**:

  * Deployed in private subnets
  * Accessible only via private networking
* **TLS**:

  * Not exposed publicly
* **Infrastructure Management**:

  * Provisioned via CDK
  * Owned by the Billing service infrastructure stack

The Billing service is never directly accessible by clients or external consumers.

---

### 4.2 Spatialyn

#### Spatialyn Landing Page

* **Domain**: `spatialyn.corenovus.com`
* **Purpose**: Product landing and marketing website
* **DNS Record**:

  * Route 53 alias record → CloudFront distribution
* **Hosting**:

  * AWS CloudFront
* **TLS**:

  * Shared ACM wildcard certificate
* **Infrastructure Management**:

  * Managed independently from Ainalyn platform infrastructure

---

## 5. Infrastructure Repository Boundaries

### `ainalyn-infra`

The `ainalyn-infra` repository is responsible for provisioning **shared, cross-service infrastructure**, including:

* VPC and subnet topology
* Network-level isolation (public vs private)
* Base security group patterns

It does **not** manage:

* CloudFront distributions
* Website hosting
* Product-specific application stacks

---

## 6. Security Characteristics (As Deployed)

* Only one public API domain exists:

  * `api.corenovus.com`
* Internal services do not expose public DNS records
* Billing is accessible only via private networking
* Marketing and landing sites are isolated from execution APIs
* TLS certificates are centrally managed and reused

---

## 7. References

* Platform boundary and authority definitions:
  [https://github.com/CoreNovus/ainalyn-boundary](https://github.com/CoreNovus/ainalyn-boundary)