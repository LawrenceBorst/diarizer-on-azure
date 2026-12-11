# Diarizer on Azure ML
A sandbox in which we train a diarizer and deploy it on Azure ML.

We follow best practices and simulate production conditions. We therefore look at, among other things:
- Infrastructure as Code with Terraform
- Using MLflow for experiment tracking
- DVC for dataset versioning
- Simulated data drift and continuous evaluation
- Slice-based evaluation
- Data quality gates
- Model versioning
- Docker (over Conda)
- Automated retraining

I chose this stack as it is appropriate for the job. Where I work we are also looking at greenfield projects, and choosing a stack
that is familiar to many MLEs is ideal. I deliberately chose against using Bicep for IaC and Azure ML Data Assets for dataset versioning for
flexibility and more control.
