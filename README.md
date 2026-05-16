# AI-Based Automated Proofreading System

This project uses eScriptorium OCR and LanguageTool to extract and correct text from scanned documents and Wikipedia pages.

## Features
- OCR text extraction
- Grammar correction
- Spell checking
- OCR accuracy calculation
- PDF/image support

## Tools Used
- eScriptorium
- LanguageTool
- Docker
- Linux
- Python

## Workflow
Document Upload → OCR Extraction → Proofreading → Corrected Output

## Installation

```bash
sudo apt update
sudo apt install git docker.io docker-compose -y
git clone https://github.com/yourusername/projectname.git
cd projectname
sudo docker compose up
