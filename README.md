# Autotouch AI Scoop Bucket

[![Validate Manifests](https://github.com/Autotouch-AI/scoop-bucket/actions/workflows/validate.yml/badge.svg)](https://github.com/Autotouch-AI/scoop-bucket/actions/workflows/validate.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Official [Scoop](https://scoop.sh) bucket for [Autotouch AI](https://www.autotouch.ai) on Windows.

Autotouch is the AI-first sales engagement platform for growing sales teams. AI agents research accounts, find verified emails and mobiles, build sequences and queue parallel-dialer calls. Reps approve every email and message before it goes out, and have the conversations.

## Installation

```powershell
scoop bucket add autotouch https://github.com/Autotouch-AI/scoop-bucket
scoop install autotouch
```

## Quickstart

```powershell
$env:AUTOTOUCH_API_KEY = "your-api-key"

autotouch --version
autotouch auth check
autotouch leads query --search "acme.com" --limit 25
autotouch companies query --search "acme" --limit 25
```

## Resources

- [Autotouch AI](https://www.autotouch.ai)
- [REST API Quickstart](https://www.autotouch.ai/docs/api/quickstart)
- [Autotouch Go SDK & CLI](https://github.com/Autotouch-AI/autotouch-go)

## License

MIT — see [LICENSE](LICENSE).
