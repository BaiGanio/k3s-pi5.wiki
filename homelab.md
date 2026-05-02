<html><head></head><body><h1>🏗️ Homelab DevOps Platform — Career-Ready Project Guide</h1>
<blockquote>
<p><strong>Your profile:</strong> .NET / Angular developer, 11+ years experience, Azure, GCP, Azure DevOps, GitHub. Targeting DevOps / Cloud Engineering roles.
<strong>Your hardware:</strong> MacBook M1 32GB · Raspberry Pi 5 8GB + 500GB SSD · Asus X540S 4GB + 1TB HDD (worker node + MinIO storage + kiosk display)</p>
</blockquote>
<hr>
<h2>Why This Project Matters</h2>
<p>Most DevOps job listings require hands-on experience with Kubernetes, IaC, CI/CD pipelines, and observability. Cloud certifications help, but a <strong>live, running homelab</strong> that you can demo in an interview is a genuine differentiator. It shows you didn't just pass a test — you built something real.</p>
<p>Your .NET and Azure background is a major advantage here. You're not starting from scratch; you're bridging what you know into the operational side of engineering — exactly what companies want from a senior DevOps hire.</p>
<hr>
<h2>Hardware Roles</h2>

Machine | Role | Rationale
-- | -- | --
MacBook M1 32GB | Dev workstation + control access | kubectl, Terraform, code, Docker builds
Raspberry Pi 5 8GB + SSD | Kubernetes master node + core services | Fast SSD + sufficient RAM makes it a solid k3s control plane; hosts CI/CD, ArgoCD, Prometheus/Grafana
Asus X540S 4GB + HDD | k3s worker node + MinIO storage + Grafana kiosk display | 1TB HDD ideal for bulk object storage; lightweight enough to run a kiosk browser alongside workloads


<hr>
<p><em>Built on your own hardware. Owned end-to-end. That's the point.</em></p></body></html>