# MediConnect: first version

The first infrastructure and service code of [MediConnect](https://mediconnect.zahidul-islam.com), from the beginning of 2026. It is kept to show how the platform started. **It is not running and not maintained: use the current repositories.**

| For | Go to |
|---|---|
| Services, infrastructure and all documents | [mediconnect-infrastructure-production](https://github.com/Zahidulislam2222/mediconnect-infrastructure-production) |
| Website and apps for Windows, Android and iPhone | [mediconnect-hub](https://github.com/Zahidulislam2222/mediconnect-hub) |
| Articles | [mediconnect-cms](https://github.com/Zahidulislam2222/mediconnect-cms) |
| Knowledge search | [mediconnect-rag](https://github.com/Zahidulislam2222/mediconnect-rag) |

## What is here

| Folder | Content |
|---|---|
| `modules/` | Terraform modules for AWS, Azure and Google Cloud |
| `environments/prod` | The environment that joined them |
| `src/` | Early functions: records, prescriptions, devices, video, symptom checker, analysis |

## What changed since

| Then | Now |
|---|---|
| Single functions per task | Seven services with shared security code |
| Three clouds side by side | Cloud Run and AWS in a US and an EU region; the rest is reference |
| No apps | Website, Windows, Android and iPhone |

Do not deploy this code: its packages are old and its access rules were replaced. Running Terraform from here creates paid resources. Questions go to the current repositories, security reports to their [security policy](https://github.com/Zahidulislam2222/mediconnect-infrastructure-production/blob/main/SECURITY.md).

Maintainer: [Zahidul Islam](https://github.com/Zahidulislam2222)
