# YouCode

> An AI-powered code editor built on VS Code, powered by GitHub Copilot SDK.

## Overview

YouCode is a next-generation code editor that integrates GitHub Copilot's agentic capabilities directly into the development experience. Built on the robust VS Code foundation, YouCode provides:

- **AI-Powered Chat** - Integrated chat panel powered by GitHub Copilot SDK
- **Multiple Model Support** - Choose from various AI models (GPT-4.1, GPT-5, Claude, etc.)
- **Agent Skills** - Extensible agent capabilities for advanced workflows
- **Full VS Code Compatibility** - All your favorite extensions and features

## Getting Started

### Prerequisites

- Node.js 18+
- Git
- GitHub Copilot CLI installed and authenticated

### Build from Source

```bash
# Clone the repository
git clone https://github.com/KNIGHTABDO/YouCode.git
cd YouCode

# Install dependencies
npm install

# Compile
npm run compile

# Run
npm run electron
```

## Architecture

YouCode follows the VS Code layered architecture:

```
src/vs/
├── base/         # Foundation utilities
├── platform/     # Platform services
├── editor/       # Text editor core
└── workbench/    # Main application
    └── contrib/
        └── chat/  # AI Chat integration (Copilot SDK)
```

## Contributing

Contributions are welcome! Please read our contributing guidelines before submitting PRs.

## License

MIT License - see [LICENSE.txt](LICENSE.txt)

## Acknowledgments

- Built on [Visual Studio Code](https://github.com/microsoft/vscode)
- Powered by [GitHub Copilot SDK](https://github.com/github/copilot-sdk)
