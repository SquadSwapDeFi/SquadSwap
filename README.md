# SquadSwap

SquadSwap is a decentralized exchange (DEX) platform that enables users to swap tokens securely and efficiently. Built on PancakeSwap infrastructure, this platform offers multi-chain support, concentrated liquidity pools, and advanced trading features.

## 🚀 Features

- **Token Swapping**: Support for V2 and V3 liquidity pools
- **Multi-Chain**: BSC, Ethereum, and other EVM-compatible chains
- **Concentrated Liquidity**: Uniswap V3-style efficient capital utilization
- **Smart Routing**: Automatic route optimization for best prices
- **Yield Farming**: Reward programs for liquidity providers
- **Staking Pools**: Token staking and reward earning
- **Bridge**: Cross-chain token transfers
- **Multi-Language Support**: Available in 29 different languages

## 📋 Requirements

- Node.js >= 16.0.0
- pnpm 8.6.0

## 🛠️ Installation

```bash
# Install dependencies
pnpm install

# Start development server
pnpm dev

# Run bridge app in development mode
pnpm dev:bridge

# Build for production
pnpm build

# Start application after build
pnpm start
```

## 📁 Project Structure

```
SquadSwap/
├── apps/                   # Main applications
│   ├── web/                # Main DEX interface
│   ├── bridge/             # Bridge application
│   └── e2e/                # Cypress E2E tests
├── packages/               # Shared packages
│   ├── sdk/                # Core SDK
│   ├── v3-sdk/             # V3 liquidity SDK
│   ├── smart-router/       # Smart routing
│   ├── uikit/              # UI component library
│   ├── tokens/             # Token configurations
│   ├── farms/              # Farm configurations
│   ├── pools/              # Pool configurations
│   ├── wagmi/              # Wagmi extensions
│   ├── utils/              # Utility functions
│   └── localization/       # Multi-language support
├── apis/                   # Cloudflare Worker APIs
│   ├── farms/              # Farm data API
│   ├── routing/            # Routing calculations
│   ├── proxy-worker/       # Proxy service
│   └── image-optimizer/    # Image optimization
└── locales/                # Language files
```

## 🔧 Technology Stack

### Frontend
- **Framework**: Next.js 13.4.2 (React 18.2.0)
- **Styling**: Styled Components, Tailwind CSS, Vanilla Extract
- **State Management**: Redux Toolkit, React Query, Jotai, SWR
- **UI**: Custom UIKit, Material UI, Framer Motion, Recharts/D3

### Web3/Blockchain
- **Ethereum Libraries**: Ethers.js v5, Viem, Wagmi
- **DEX Features**: Custom swap SDKs, V3 support, smart routing

### Infrastructure
- **Monorepo**: pnpm workspaces + Turborepo
- **API**: Cloudflare Workers
- **Testing**: Vitest (unit tests), Cypress (E2E)
- **Monitoring**: Sentry, Next Axiom

## 📝 Available Commands

```bash
# Development
pnpm dev                    # Run web app in development mode
pnpm dev:bridge             # Run bridge app in development mode
pnpm storybook              # Start Storybook

# Build
pnpm build                  # Build web application
pnpm build:bridge           # Build bridge application
pnpm build:packages         # Build all packages

# Test and Lint
pnpm test:ci                # Run CI tests
pnpm lint                   # Run lint checks
pnpm format:check           # Check code formatting
pnpm format:write           # Fix code formatting
pnpm e2e:ci                 # Run E2E tests

# Other
pnpm clean                  # Clean (node_modules and .turbo)
pnpm changeset              # Create changeset
pnpm version-packages       # Update package versions
pnpm release-packages       # Publish packages
```
