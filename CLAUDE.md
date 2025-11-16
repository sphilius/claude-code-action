# CLAUDE.md

This file provides guidance to Claude Code when working with code in this repository.

## Project Overview

**Claude Code GitHub Action** is a production-ready GitHub Action that integrates Claude AI as an intelligent code assistant. It enables teams to request code reviews, ask questions, and implement changes directly through GitHub comments.

**Current Version**: 1.0.0 (Beta)
**Runtime**: Bun 1.2.11
**Language**: TypeScript 5.8.3
**Codebase Size**: ~2,084 lines across 26 source files

## Development Tools

### Required Tools

- **Bun 1.2.11**: Runtime environment and package manager
- **Docker**: Required for local testing with `act`
- **act**: Tool for running GitHub Actions locally (auto-installed by test script)

### Available Scripts

```bash
# Development
bun install              # Install dependencies
bun run typecheck        # Run TypeScript type checking

# Testing
bun test                 # Run all unit tests
./test-local.sh          # Run integration tests with act (requires ANTHROPIC_API_KEY)

# Formatting
bun run format           # Format code with Prettier
bun run format:check     # Check code formatting without modifying
```

## Architecture Overview

### Execution Pipeline

The action follows a multi-stage pipeline:

```
GitHub Event → Trigger Validation → Data Fetching → Branch Setup
→ Prompt Creation → MCP Configuration → Claude Execution → Comment Updates
```

### Core Components

#### 1. Entrypoints (`src/entrypoints/`)

- **`prepare.ts`** (400+ lines): Main orchestrator that:
  - Validates trigger detection (comment text, PR/issue assignment)
  - Checks user permissions (requires write access)
  - Verifies human actor (blocks bot accounts)
  - Fetches GitHub data and creates initial comment
  - Sets up branch (checkout PR or create new)
  - Generates prompt and configures MCP servers
  - Invokes claude-code-base-action

- **`update-comment-link.ts`**: Post-execution step that updates the initial comment with job run links

#### 2. GitHub Integration (`src/github/`)

**API Layer** (`src/github/api/`):
- `client.ts`: GitHub REST and GraphQL client setup
- `queries.ts`: GraphQL queries for PR/issue data, files, comments

**Context** (`src/github/context.ts`):
- Parses GitHub webhook events
- Determines event type (PR comment, issue, review, etc.)

**Data Layer** (`src/github/data/`):
- **`fetcher.ts`**: Fetches PR/issue metadata, comments, files, and changed files
- **`formatter.ts`**: Converts GitHub data to Claude-readable markdown format

**Operations** (`src/github/operations/`):
- **`branch.ts`**: Branch creation and checkout logic
  - Open PRs → checkout existing branch
  - Issues/Closed PRs → create new timestamped branch
  - Uses shallow clones (depth=20 for PRs, depth=1 for new branches)

- **`comment-logic.ts`**: Comment handling strategy

- **`comments/`**: Comment creation and updating
  - Initial tracking comment creation
  - Progress checkbox updates
  - Job link posting

**Validation** (`src/github/validation/`):
- **`trigger.ts`**: Detects trigger phrase in comments/titles/bodies
- **`actor.ts`**: Verifies human actor (not bot)
- **`permissions.ts`**: Checks user has write access

**Utils** (`src/github/utils/`):
- **`image-downloader.ts`**: Downloads images from comments for Claude analysis
- **`sanitizer.ts`**: Sanitizes user input

#### 3. Prompt Creation (`src/create-prompt/`)

- **`index.ts`** (600+ lines): Sophisticated prompt generation
  - Formats PR/issue context (metadata, comments, files, diffs)
  - Includes custom instructions and direct prompts
  - Adds tool allowlists/blocklists
  - Provides detailed git operation guidelines
  - Embeds branch-specific instructions

#### 4. MCP Integration (`src/mcp/`)

- **`install-mcp-server.ts`**: Configures MCP servers
  - Built-in GitHub MCP server (Docker-based)
  - Custom file operations MCP server
  - User-defined MCP servers from config

- **`github-file-ops-server.ts`**: Custom MCP server for:
  - `commit_files`: Commits and pushes changes
  - `delete_files`: Deletes files from repo
  - `update_claude_comment`: Updates progress comment

#### 5. Types (`src/types/`)

- **`github.ts`**: TypeScript interfaces for GitHub data structures
  - PR metadata, comments, files, reviews

### Project Structure

```
claude-code-action/
├── src/
│   ├── entrypoints/
│   │   ├── prepare.ts              # Main orchestrator (400+ lines)
│   │   └── update-comment-link.ts  # Post-execution comment updater
│   ├── github/
│   │   ├── api/
│   │   │   ├── client.ts           # GitHub API clients
│   │   │   └── queries.ts          # GraphQL queries
│   │   ├── context.ts              # Parse GitHub events
│   │   ├── data/
│   │   │   ├── fetcher.ts          # Fetch PR/issue/comment data
│   │   │   └── formatter.ts        # Format data for Claude
│   │   ├── operations/
│   │   │   ├── branch.ts           # Branch creation/checkout
│   │   │   ├── comment-logic.ts    # Comment handling strategy
│   │   │   └── comments/
│   │   │       ├── initial.ts      # Create initial comment
│   │   │       └── update.ts       # Update with progress
│   │   ├── validation/
│   │   │   ├── trigger.ts          # Detect trigger phrase
│   │   │   ├── actor.ts            # Verify human actor
│   │   │   └── permissions.ts      # Check write access
│   │   ├── utils/
│   │   │   ├── image-downloader.ts # Download comment images
│   │   │   └── sanitizer.ts        # Sanitize inputs
│   │   └── token.ts                # GitHub token management
│   ├── create-prompt/
│   │   └── index.ts                # Prompt generation (600+ lines)
│   ├── mcp/
│   │   ├── install-mcp-server.ts   # MCP server configuration
│   │   └── github-file-ops-server.ts # Custom MCP server
│   └── types/
│       └── github.ts               # TypeScript type definitions
├── tests/                           # 14 test files (~1,400 lines)
│   ├── branch-cleanup.test.ts
│   ├── comment-logic.test.ts
│   ├── create-prompt.test.ts       # Comprehensive prompt tests
│   ├── data-formatter.test.ts
│   ├── image-downloader.test.ts
│   ├── install-mcp-server.test.ts
│   ├── trigger-validation.test.ts
│   └── ...
├── examples/                        # Example workflow files
├── action.yml                       # Composite action definition
├── package.json
├── tsconfig.json
└── README.md

```

### Key Design Patterns

1. **Separation of Concerns**: Clear boundaries between GitHub API, data formatting, prompt creation, and MCP integration
2. **Type Safety**: Full TypeScript coverage with strict mode
3. **Testability**: Modular design enables comprehensive unit testing
4. **Security Layers**: Multiple validation steps (trigger, actor, permissions)
5. **Extensibility**: MCP server integration for custom tooling

## Testing Guide

### Unit Tests

```bash
bun test                    # Run all tests
bun test branch             # Run specific test file
bun test --watch            # Watch mode
```

**Test Coverage**:
- Branch operations and cleanup
- Comment logic and formatting
- Prompt generation (comprehensive)
- Data formatting
- Image downloading
- MCP server installation
- Trigger detection
- Permission validation
- Sanitization

### Integration Tests

```bash
export ANTHROPIC_API_KEY="your-key-here"
./test-local.sh
```

Uses `act` to run GitHub Actions locally with Docker. On Apple Silicon, automatically uses `--container-architecture linux/amd64`.

### Testing Best Practices

1. **Always run tests before commits**: `bun test && bun run typecheck`
2. **Test with act for workflow changes**: Validates actual GitHub Actions behavior
3. **Add tests for new features**: Maintain test coverage
4. **Use type checking**: Catch errors early with `bun run typecheck`

## Security Considerations

### Access Control Layers

1. **Repository Permissions**: Only users with write access can trigger
2. **Human Verification**: Blocks GitHub Apps and bot accounts
3. **Token Scoping**: Short-lived tokens limited to current repository
4. **Tool Restrictions**: Default blocklist for Bash, WebSearch, WebFetch

### Commit Security

- **Automatic GPG Signing**: All commits are signed
- **Non-destructive Operations**: No force pushes, rebases by default
- **Branch Restrictions**: Cannot push to branches other than target

### API Key Security

⚠️ **CRITICAL**: Never commit API keys to version control

```yaml
# ✅ CORRECT
anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}

# ❌ WRONG - Exposes key
anthropic_api_key: "sk-ant-..."
```

## Common Development Tasks

### Adding a New Feature

1. **Create feature branch**: `git checkout -b feature/your-feature`
2. **Write tests first**: Add tests in `tests/` directory
3. **Implement feature**: Follow existing patterns
4. **Run tests**: `bun test`
5. **Type check**: `bun run typecheck`
6. **Format code**: `bun run format`
7. **Test locally**: `./test-local.sh` (if workflow changes)
8. **Submit PR**: Push and create pull request

### Modifying Prompt Generation

When editing `src/create-prompt/index.ts`:

1. **Understand context structure**: Review existing formatting
2. **Maintain markdown formatting**: Claude receives markdown
3. **Update tests**: Modify `tests/create-prompt.test.ts`
4. **Test with real data**: Use `./test-local.sh` with actual PR

### Adding MCP Server Support

1. **Update `src/mcp/install-mcp-server.ts`**: Add server configuration
2. **Document in README**: Add usage examples
3. **Update allowed_tools defaults**: If applicable
4. **Add tests**: Create MCP server test cases

### Updating GitHub API Integration

When modifying `src/github/`:

1. **Use GraphQL when possible**: More efficient than REST
2. **Update queries in `api/queries.ts`**: Keep queries organized
3. **Handle rate limits**: Respect GitHub API limits
4. **Update types**: Modify `types/github.ts` for new data structures
5. **Test with real data**: Verify with actual GitHub events

## Known Limitations and Workarounds

### Limitations

❌ **Cannot access CI/CD results** → Manual copy/paste or wait for roadmap feature
❌ **Cannot submit PR reviews** → Uses comments instead
❌ **Single repository scope** → Token cannot access other repos
❌ **No workflow file modifications** → Security restriction
❌ **No bot account triggers** → Requires human actors or PAT workaround

### Common Gotchas

⚠️ **Trigger phrase must be exact word**: `@claude` works, `@claude-bot` doesn't
⚠️ **OIDC requires id-token permission**: Add `id-token: write` to workflow
⚠️ **Bash tool disabled by default**: Must explicitly enable in allowed_tools
⚠️ **Shallow clones by default**: Override in `actions/checkout` if needed

## Roadmap Highlights

Planned for v1.0 (see ROADMAP.md for full details):

1. 🎯 **GitHub Action CI results integration** - Claude can see test failures
2. 🎯 **Cross-repo support** - Work across multiple repositories
3. 🎯 **Workflow file modification** - Update GitHub Actions workflows
4. 🎯 **Better code review behavior** - Inline comments on specific lines
5. **workflow_dispatch support** - API-triggered invocations
6. **Disable commit signing option** - Enable standard git commands
7. **Bot user trigger support** - Allow automation accounts
8. **Customizable base prompts** - Template variable system

## Best Practices for Development

### Code Quality

- ✅ Use TypeScript strict mode
- ✅ Write comprehensive tests for new features
- ✅ Follow existing code patterns and conventions
- ✅ Keep functions focused and modular
- ✅ Use meaningful variable and function names
- ✅ Add JSDoc comments for complex functions

### Git Workflow

- ✅ Create feature branches from main
- ✅ Write descriptive commit messages
- ✅ Keep commits focused and atomic
- ✅ Run tests before committing
- ✅ Update documentation with code changes

### Documentation

- ✅ Update README.md for user-facing changes
- ✅ Update CLAUDE.md for development changes
- ✅ Add examples for new features
- ✅ Document breaking changes clearly
- ✅ Keep FAQ.md updated with common issues

## Important Implementation Notes

### Base Allowed Tools

The action provides these tools by default:
```
Edit, MultiEdit, Glob, Grep, LS, Read, Write,
mcp__github_file_ops__commit_files,
mcp__github_file_ops__delete_files,
mcp__github_file_ops__update_claude_comment
```

### Branch Behavior

**For Open PRs**:
- Checks out existing PR branch
- Pushes directly to PR
- Uses `git fetch --depth=20`

**For Issues/Closed PRs**:
- Creates new branch: `claude/issue-{number}-{timestamp}` or `claude/pr-{number}-{timestamp}`
- Uses `git fetch --depth=1`
- Provides PR creation link

### Authentication Flow

1. **Direct Anthropic API**: Uses `anthropic_api_key` secret
2. **AWS Bedrock**: Uses OIDC with `aws-actions/configure-aws-credentials`
3. **Google Vertex AI**: Uses OIDC with `google-github-actions/auth`

All methods require GitHub token for repository operations (auto-generated or custom).

## Resources

- **Main README**: Comprehensive user documentation
- **FAQ.md**: Common questions and troubleshooting
- **CONTRIBUTING.md**: Contribution guidelines
- **ROADMAP.md**: Future feature plans
- **SYNOPSIS.md**: Detailed project overview and status
- **Base Action**: https://github.com/anthropics/claude-code-base-action
