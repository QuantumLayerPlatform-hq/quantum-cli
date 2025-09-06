# Quantum CLI

Command-line interface for the Quantum Suite platform.

## Installation

```bash
# Install via Go
go install github.com/QuantumLayerPlatform-hq/quantum-cli@latest

# Install via curl (Linux/macOS)
curl -sSL https://cli.quantum-suite.io/install.sh | bash

# Install via Homebrew (macOS)
brew install quantum-suite/tap/quantum
```

## Quick Start

```bash
# Login to Quantum Suite
quantum auth login

# Generate code
quantum agent generate "Create a REST API for user management"

# Run tests
quantum test generate --file main.go

# Deploy infrastructure
quantum infra deploy --env production

# Check system status
quantum status
```

## Commands

- `quantum agent` - AI code generation commands
- `quantum test` - Testing and quality assurance
- `quantum secure` - Security scanning and compliance
- `quantum sre` - Monitoring and reliability
- `quantum infra` - Infrastructure management

## Documentation

See the [full documentation](https://docs.quantum-suite.io/cli) for detailed command reference.
