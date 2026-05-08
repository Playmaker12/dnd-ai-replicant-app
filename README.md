# D&D AI Player Replicant — Desktop App

AI-powered tabletop companion that learns how a player plays and shows up to the table even when they can't.

## Requirements

- Windows 10/11
- [Ollama](https://ollama.com/download) installed and running
- At least 8GB RAM

## Setup

1. Download and install Ollama from https://ollama.com/download
2. Open a terminal and run:
```bash
ollama pull llama3
ollama pull llama3.2:3b
ollama pull nomic-embed-text
```
3. Download the latest release from the [Releases](../../releases) page
4. Extract the zip file
5. Run `DnD_Replicant.exe`

## Features

- Learns player personality from session logs
- Rolls dice automatically with correct ability modifiers
- Tracks HP, spells, inventory, and relationships
- Agentic action selection — AI picks its own actions
- Multi-character party support
- D&D Beyond PDF character sheet import
- World lore memory injection
- 100% local — no cloud, no API key