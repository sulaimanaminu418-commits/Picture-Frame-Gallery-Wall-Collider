# Picture Frame Gallery Wall Collider

A Clarity smart contract system that transforms the chaotic art of hanging picture frames into a data-driven experience. This project expands a single photo concept into a 19-frame alignment challenge, complete with statistical tracking and template management.

## Overview

Picture Frame Gallery Wall Collider is a blockchain-based system designed to manage and track the complex process of creating gallery walls. It combines craft paper templates with statistical visualization to help users navigate the nightmare of perfectly aligned frames.

## Architecture

The system consists of two core smart contracts:

### 1. Paper Template Field Mapper
Manages craft paper templates and field mappings for gallery wall layouts. This contract handles:
- Template creation and storage
- Wall surface area calculations
- Field mapping for frame positioning
- Template retrieval and updates

### 2. Nail Hole Statistics Visualizer
Tracks and visualizes hanging attempts with comprehensive statistics:
- Attempt counting per frame
- Success/failure rate tracking
- Abstract acceptance threshold monitoring
- Historical data visualization support

## Features

- **Template Management**: Create and manage craft paper templates for different wall configurations
- **Statistical Tracking**: Monitor every nail hole attempt with detailed metrics
- **Data Persistence**: All data stored immutably on the Stacks blockchain
- **Simple API**: Clean, straightforward Clarity functions for easy integration

## Smart Contract Details

### Paper Template Field Mapper
- Stores templates with metadata (dimensions, frame count, surface coverage)
- Maps field positions for optimal frame placement
- Provides query functions for template retrieval

### Nail Hole Statistics Visualizer
- Records each hanging attempt with timestamp
- Calculates success rates and trends
- Identifies when to accept "abstract" arrangements
- Provides statistical summaries for decision-making

## Technology Stack

- **Language**: Clarity (Smart Contract Language for Stacks)
- **Development Environment**: Clarinet
- **Blockchain**: Stacks
- **Testing**: Clarinet Test Framework

## Getting Started

### Prerequisites
- Clarinet installed ([Installation Guide](https://docs.hiro.so/clarinet))
- Node.js (v14 or higher)
- Basic understanding of Clarity and blockchain concepts

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd Picture-Frame-Gallery-Wall-Collider
```

2. Install dependencies:
```bash
npm install
```

3. Check contract syntax:
```bash
clarinet check
```

4. Run tests:
```bash
clarinet test
```

## Usage

### Deploying Contracts

Deploy to local testnet:
```bash
clarinet integrate
```

Deploy to Stacks testnet or mainnet using Clarinet deployment plans.

### Interacting with Contracts

Use Clarinet console for interactive testing:
```bash
clarinet console
```

Example interactions:
```clarity
;; Create a template
(contract-call? .paper-template-field-mapper create-template u100 u200 u19)

;; Record an attempt
(contract-call? .nail-hole-statistics-visualizer record-attempt u1 true)

;; Query statistics
(contract-call? .nail-hole-statistics-visualizer get-frame-stats u1)
```

## Contract Functions

### Paper Template Field Mapper
- `create-template`: Initialize new wall template
- `map-field`: Define frame position
- `get-template`: Retrieve template data
- `update-coverage`: Modify surface coverage calculations

### Nail Hole Statistics Visualizer
- `record-attempt`: Log a hanging attempt
- `get-frame-stats`: Retrieve statistics for a specific frame
- `calculate-success-rate`: Compute overall success metrics
- `check-abstract-threshold`: Determine if "abstract" is acceptable

## Testing

Comprehensive test suite included for both contracts:

```bash
clarinet test
```

Test coverage includes:
- Template creation and retrieval
- Attempt tracking and statistics
- Edge cases and error handling
- Multi-user scenarios

## Project Structure

```
Picture-Frame-Gallery-Wall-Collider/
├── contracts/
│   ├── paper-template-field-mapper.clar
│   └── nail-hole-statistics-visualizer.clar
├── tests/
│   ├── paper-template-field-mapper.test.ts
│   └── nail-hole-statistics-visualizer.test.ts
├── settings/
│   ├── Devnet.toml
│   ├── Testnet.toml
│   └── Mainnet.toml
├── Clarinet.toml
├── package.json
└── README.md
```

## Contributing

Contributions welcome! Please follow these guidelines:
1. Fork the repository
2. Create a feature branch
3. Write tests for new functionality
4. Ensure `clarinet check` passes
5. Submit a pull request

## License

MIT License - See LICENSE file for details

## Acknowledgments

Inspired by the universal struggle of hanging picture frames and the inevitable acceptance that "close enough" is sometimes perfectly acceptable.

## Support

For issues, questions, or suggestions, please open an issue on GitHub.

---

*Expands one photo into a 19-frame alignment nightmare.*
