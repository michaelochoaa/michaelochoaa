# Michael Ochoa

Cybersecurity Analyst at Triple Point Security, working inside a Microsoft 365 GCC High environment supporting DoD contractors under CMMC and NIST SP 800-171. Starting the Master of Information and Cybersecurity program at UC Berkeley in Fall 2026.

Day to day, I work across Microsoft Defender XDR, Intune, and Entra ID: phishing triage, endpoint compliance, and vulnerability management in a compliance-scoped tenant. The three projects below are the automated, public versions of that work: what a repeatable pipeline looks like for the same decisions I make manually every week.

## Projects

**[cve-triage-agent](https://github.com/michaelochoaa/cve-triage-agent)**
Matches an asset inventory against live NVD and CISA KEV data, then scores patch priority using CVSS severity, real-world exploitation status, and asset exposure, not CVSS alone. LLM reasoning when an API key is set, deterministic heuristic fallback when it isn't.

**[cloud-posture-scanner](https://github.com/michaelochoaa/cloud-posture-scanner)**
Statically scans Terraform for AWS and Azure misconfigurations before anything reaches `terraform apply`, and maps every finding to a CIS Benchmark control and a NIST SP 800-53 Rev. 5 control. Real HCL2 parsing, not regex.

**[phishing-triage-ai](https://github.com/michaelochoaa/phishing-triage-ai)**
Takes a raw email and returns a risk verdict, extracted indicators of compromise, and an analyst-ready report. Deterministic IOC extraction runs first and always; an LLM reasons over that evidence when available, with an automatic fallback to a transparent heuristic scorer.

All three: Python, FastAPI, Pydantic v2, pytest, and a CLI that runs with no server and no API key required.

## Connect

LinkedIn: [in/michael-ochoavt26](https://www.linkedin.com/in/michael-ochoavt26/)
