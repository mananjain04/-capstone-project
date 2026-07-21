# CLAUDE.md - Capstone Guidelines & Conventions

## Stack Architecture
- **Runtime**: Node.js (LTS v20+)
- **Language**: JavaScript (ESNext) / HTML5 / CSS3
- **Version Control**: Git & GitHub
- **AI Assistant Platform**: Claude Code / Cursor / Antigravity

## Development & Test Commands
- `npm test`: Run unit tests
- `npm run dev`: Start local development server
- `npm run build`: Build production assets
- `git status`: Check local status before committing

## Code & Commit Conventions

### Git Commit Style (Conventional Commits 1.0.0)
All commit messages MUST strictly follow the Conventional Commits specification:
`<type>[optional scope]: <description>`

Common Types:
- `feat`: A new feature
- `fix`: A bug fix
- `docs`: Documentation only changes
- `style`: Changes that do not affect the meaning of the code
- `refactor`: A code change that neither fixes a bug nor adds a feature
- `test`: Adding missing tests or correcting existing tests
- `chore`: Changes to the build process or auxiliary tools and libraries

### Code Style Guidelines
- Use clean, modern ES6+ syntax.
- Write modular, reusable functions with proper documentation.
- Maintain consistent indentation (2 spaces) and strict linting compliance.
