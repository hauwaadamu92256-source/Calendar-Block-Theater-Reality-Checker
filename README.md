# Calendar Block Theater Reality Checker

## Overview

The **Calendar Block Theater Reality Checker** is a blockchain-based system built on the Stacks blockchain using Clarity smart contracts. This project exposes the gap between planned productivity ("calendar cosplay") and actual execution by comparing time-blocked calendar events against real telemetry data.

## Concept

This system serves as a performance art index calculator and accountability tool that:
- Tracks the difference between planned deep work blocks and actual activity
- Prosecutes recurring events that are repeatedly rescheduled without execution
- Provides immutable, on-chain accountability for productivity commitments

## Architecture

The system consists of two primary smart contracts:

### 1. Time Block vs Telemetry Diff Contract
This contract compares planned calendar blocks against actual keyboard/mouse/app usage telemetry to compute a "performance art index" - a metric representing the delta between intention and reality.

**Key Features:**
- Register time blocks with planned start/end times and activity type
- Submit telemetry data proving actual work completed
- Calculate performance scores based on alignment
- Maintain historical records for accountability

### 2. Snooze Recurring Event Prosecutor Contract
This contract indicts recurring calendar events that have been rescheduled excessively without completion, exposing chronic procrastination patterns.

**Key Features:**
- Track recurring events and their execution status
- Count reschedule attempts per event
- Auto-indict events exceeding threshold (8+ reschedules)
- Generate accountability reports

## Use Cases

- **Personal Accountability**: Track your own productivity theater vs. reality
- **Team Transparency**: Share performance metrics within organizations
- **Habit Formation**: Use on-chain consequences to build better scheduling habits
- **Research**: Analyze patterns in planning vs. execution across populations

## Technology Stack

- **Blockchain**: Stacks (Bitcoin L2)
- **Smart Contract Language**: Clarity
- **Development Framework**: Clarinet
- **Data Types**: Time blocks, telemetry records, event schedules

## Getting Started

### Prerequisites
- Clarinet CLI installed
- Node.js and npm
- Git

### Installation

```bash
git clone https://github.com/hauwaadamu92256-source/Calendar-Block-Theater-Reality-Checker.git
cd Calendar-Block-Theater-Reality-Checker
npm install
```

### Running Tests

```bash
clarinet test
```

### Checking Contract Syntax

```bash
clarinet check
```

## Smart Contract Details

### Time Block Performance Tracking
- Users register planned work blocks with metadata
- Submit proof of actual work via telemetry snapshots
- System calculates alignment scores
- Historical data is immutable and queryable

### Recurring Event Prosecution
- Events registered with recurrence patterns
- Each reschedule increments a counter
- Automatic indictment at threshold
- Public accountability ledger

## Contributing

Contributions are welcome! Please submit pull requests with:
- Clear descriptions of changes
- Test coverage for new features
- Adherence to Clarity best practices

## License

MIT License

## Acknowledgments

Built for those brave enough to face the truth about their calendar management.

---

*"The first step to productivity is admitting you have a calendar problem."*
