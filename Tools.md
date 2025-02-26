Welcome to the devsecops_framework wiki!


Snyk:

Snyk is a popular tool for finding vulnerabilities in your project’s dependencies. It supports multiple languages and is great for securing open-source packages and containers.
Action: uses: snyk/actions/node@master
Checkov:

Checkov is used for scanning Infrastructure as Code (IaC) for security misconfigurations. It supports Terraform, CloudFormation, Kubernetes, and other IaC tools.
Action: uses: bridgecrewio/checkov-action@v1
Git Secrets:

Git Secrets is a tool to scan your Git history for sensitive information such as AWS credentials and other secrets that might have been committed.
Command: git secrets --scan
CodeQL:

CodeQL is an advanced code scanning tool that identifies security vulnerabilities and bugs across multiple programming languages. GitHub has native support for CodeQL.
Action: uses: github/codeql-action/analyze@v2
Bandit (Optional for Python projects):

Bandit is a Python security linter that finds common security issues in Python code.
Command: bandit -r .
Clair (Optional for Docker image scanning):

Clair is an open-source container image vulnerability scanner. You can use it to scan your Docker images for known vulnerabilities, as an alternative to Trivy.
Command: docker run --rm -e CLAIR_PORT=5432 quay.io/coreos/clair:latest -c http://clair:6060