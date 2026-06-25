# Data Flow

> _Auto-generated DeepWiki. Derived from static analysis of the repository at the referenced commit. Verify against source before relying on operational details._

```mermaid
graph LR
    In["Input / request"]
    In --> N0["Section 2 - Read, Generate, Modify Congiruations"]
    N0 --> N1["Section 5 - Remote State Management"]
    N1 --> N2["Section 4 - Terraform Modules & Workspaces"]
    N2 --> N3["Section 1 - Deploying Infrastructure with Terraform"]
    N3 --> N4["Section 6 - Security Primer"]
    N4 --> N5["Section 3 - Terraform Provisioners"]
    N5 --> Out["Output / response"]
```
