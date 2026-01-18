# Master Prompts

This directory contains three copy-pasteable master prompts designed to bootstrap different aspects of the Remote Integrity Group / Remote Integrity Alliance project.

## Files

1. **`01-cursor-master-prompt.md`** - For Cursor IDE
   - Use this in Cursor's chat to build out the repository structure, architecture, and initial documentation
   - Includes instructions for loading context from `chats/chat1.md`
   - Generates docs, architecture, and public-facing files

2. **`02-canva-master-prompt.md`** - For Canva / Branding
   - Use this with Canva's Magic Write or similar AI assistant
   - Generates brand positioning, visual identity, slide deck structure, and asset suggestions
   - Paste key parts of the thread context after the prompt

3. **`03-github-copilot-master-prompt.md`** - For GitHub / Copilot
   - Use this in GitHub Copilot Chat or similar GitHub AI assistants
   - Generates public-facing documentation (README, CONTRIBUTING, CODE_OF_CONDUCT, SECURITY)
   - Creates GitHub labels and initial issues

## Usage

Each prompt is self-contained and ready to copy-paste. The file paths have been customized to reference `chats/chat1.md` as the thread context source.

**Note:** The thread context file (`chats/chat1.md`) should be added to `.gitignore` before making the repo public, as it contains internal planning discussions.
