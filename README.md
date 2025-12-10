# FormPilot

FormPilot is a robust CLI tool for managing local Formbricks environments, powered by Python and Generative AI.

## Features
- 🐳 **Docker Automation**: One-command setup (`up`/`down`).
- 🤖 **AI Data Generation**: Uses Gemini to create realistic surveys, users, and responses.
- 🌱 **Smart Seeding**: Automatically populates your local instance via APIs.

## Requirements
- Python 3.9+
- Docker
- Gemini API Key

## Setup
1. `pip install -r requirements.txt`
2. Copy `.env.example` to `.env` and fill in keys.

## Usage
- `python main.py formbricks up`
- `python main.py formbricks generate`
- `python main.py formbricks seed`
- `python main.py formbricks down`
