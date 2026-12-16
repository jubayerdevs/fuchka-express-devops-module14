Mission 1 – Pipeline Makeover

This mission improves the Jenkins CI/CD pipeline by implementing better build management, deployment safety, and maintainability.

Before	After	Reason
No timeout	30-minute timeout	Avoid hanging jobs
No timestamps	timestamps()	Easier troubleshooting
Unlimited builds	Keep 10 builds	Storage management
Repeated values	Environment variables	Maintainability
No target parameter	DEPLOY_TARGET	Multiple deployment targets
Push all branches	Main only	Safe publishing
Deploy all branches	Main only	Safe deployment
Concurrent builds	Disabled	Avoid deployment conflicts
