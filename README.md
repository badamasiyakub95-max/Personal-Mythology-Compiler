# Personal Mythology Compiler

A blockchain-based system that builds cohesive narratives from your commits, photos, and notes by linking artifacts into canonical life-events with citations.

## Overview

Personal Mythology Compiler is a decentralized smart contract system built on the Stacks blockchain using Clarity. It transforms scattered digital artifacts into a unified personal narrative, creating a coherent story from your digital footprint.

## Core Concepts

### Memory De-duplication Index
The memory de-duplication index contract links various artifacts (commits, photos, notes) into canonical life-events with proper citations. This ensures that:
- No duplicate memories are stored
- Related artifacts are connected to central events
- Citations provide traceability and context
- Events maintain chronological and thematic coherence

### Arc Coherence Optimizer
The arc coherence optimizer contract analyzes your existing narrative and suggests next moves that fit the story you want to tell. It provides:
- Narrative consistency checking
- Story arc recommendations
- Contextual suggestions for future actions
- Thematic alignment guidance

## Features

- **Artifact Registration**: Store and categorize personal digital artifacts
- **Event Canonicalization**: Link multiple artifacts to single life-events
- **Citation Management**: Track sources and references for all events
- **Narrative Optimization**: Get suggestions for maintaining story coherence
- **Decentralized Storage**: All data stored on-chain with cryptographic security

## Technical Stack

- **Blockchain**: Stacks
- **Smart Contract Language**: Clarity
- **Development Framework**: Clarinet

## Smart Contracts

### memory-de-duplication-index
Links artifacts into canonical life-events with citations, managing the core data structure of personal memories.

### arc-coherence-optimizer
Suggests next moves that fit the story you want to tell, providing narrative intelligence layer.

## Getting Started

### Prerequisites
- Clarinet CLI installed
- Stacks wallet
- Basic understanding of Clarity smart contracts

### Installation

```bash
git clone <repository-url>
cd Personal-Mythology-Compiler
clarinet check
```

### Testing

```bash
clarinet test
```

### Deployment

```bash
clarinet deploy
```

## Usage

1. Register your digital artifacts (commits, photos, notes)
2. Create canonical life-events
3. Link artifacts to events with citations
4. Request narrative coherence suggestions
5. Build your personal mythology

## Architecture

The system consists of two interconnected smart contracts that work together to create a cohesive personal narrative system:

1. **Data Layer** (memory-de-duplication-index): Manages artifact storage and event canonicalization
2. **Intelligence Layer** (arc-coherence-optimizer): Provides narrative coherence and suggestions

## Security

- All artifacts and events are owned by their creators
- Immutable on-chain storage
- Cryptographic verification of all operations
- Privacy-preserving architecture

## Contributing

Contributions are welcome! Please feel free to submit pull requests.

## License

MIT License

## Contact

For questions and support, please open an issue in the repository.
