# CLAUDE.md - IRC Agent Project Guide

This document provides comprehensive guidance for AI assistants working on the IRC Agent codebase.

## Project Overview

**ircAgent** is an IRC (Internet Relay Chat) bot/agent project designed to provide automated functionality in IRC channels.

### Repository Information
- **Repository**: NakajiZaiLFC/ircAgent
- **Status**: New project (initial setup phase)
- **Type**: IRC Bot/Agent Application

## Project Goals

The IRC Agent is intended to:
- Connect to IRC servers and channels
- Respond to commands and messages
- Provide automated services (moderation, information, integration, etc.)
- Maintain persistent connections and handle reconnection logic
- Log activities and maintain state

## Codebase Structure

### Recommended Directory Layout

```
ircAgent/
├── src/                    # Source code
│   ├── index.ts           # Application entry point
│   ├── bot/               # Bot core functionality
│   │   ├── client.ts      # IRC client wrapper
│   │   ├── connection.ts  # Connection management
│   │   └── events.ts      # Event handlers
│   ├── commands/          # Command implementations
│   │   ├── index.ts       # Command registry
│   │   └── handlers/      # Individual command handlers
│   ├── plugins/           # Modular plugin system
│   ├── services/          # External service integrations
│   ├── utils/             # Utility functions
│   │   ├── logger.ts      # Logging utilities
│   │   └── config.ts      # Configuration management
│   └── types/             # TypeScript type definitions
├── config/                # Configuration files
│   ├── default.json       # Default configuration
│   └── .env.example       # Environment variables template
├── tests/                 # Test files
│   ├── unit/             # Unit tests
│   └── integration/      # Integration tests
├── docs/                 # Documentation
├── scripts/              # Build and deployment scripts
├── .gitignore
├── package.json
├── tsconfig.json
├── README.md
└── CLAUDE.md            # This file
```

## Technology Stack

### Expected Dependencies

#### Core IRC Libraries
- **irc** or **irc-framework**: IRC protocol implementation
- **node-irc** (alternative): Another popular IRC library

#### Runtime & Language
- **Node.js**: Runtime environment (v18+ recommended)
- **TypeScript**: Primary language for type safety

#### Utilities
- **dotenv**: Environment variable management
- **winston** or **pino**: Logging
- **config**: Configuration management

#### Development
- **ts-node**: TypeScript execution
- **nodemon**: Development auto-reload
- **eslint**: Code linting
- **prettier**: Code formatting
- **jest** or **vitest**: Testing framework

## Development Workflows

### Initial Setup

When setting up the project for the first time:

```bash
# Install dependencies
npm install

# Copy environment template
cp config/.env.example .env

# Build TypeScript
npm run build

# Run in development mode
npm run dev
```

### Development Cycle

1. **Feature Development**
   - Create feature branch from main: `git checkout -b feature/feature-name`
   - Implement changes with tests
   - Run linter: `npm run lint`
   - Run tests: `npm test`
   - Commit with descriptive messages

2. **Testing**
   - Write unit tests for utilities and services
   - Write integration tests for bot commands
   - Ensure >80% code coverage for critical paths

3. **Code Review & Merge**
   - Push to feature branch
   - Create pull request to main branch
   - Address review comments
   - Merge after approval

### Git Conventions

#### Branch Naming
- `feature/description`: New features
- `fix/description`: Bug fixes
- `refactor/description`: Code refactoring
- `docs/description`: Documentation updates
- `test/description`: Test additions/updates
- `claude/*`: AI assistant development branches

#### Commit Messages
Follow conventional commits:
- `feat: add command for user authentication`
- `fix: resolve reconnection loop issue`
- `refactor: simplify event handler logic`
- `docs: update API documentation`
- `test: add tests for message parser`
- `chore: update dependencies`

## Code Conventions

### TypeScript Guidelines

1. **Type Safety**
   - Always define explicit types for function parameters and return values
   - Avoid `any` type; use `unknown` when type is truly uncertain
   - Use interfaces for object shapes, types for unions/intersections

```typescript
// Good
interface IRCMessage {
  nick: string;
  channel: string;
  message: string;
  timestamp: Date;
}

function handleMessage(msg: IRCMessage): void {
  // Implementation
}

// Avoid
function handleMessage(msg: any) {
  // Implementation
}
```

2. **Naming Conventions**
   - Classes: PascalCase (`IRCClient`, `CommandHandler`)
   - Functions/methods: camelCase (`sendMessage`, `parseCommand`)
   - Constants: UPPER_SNAKE_CASE (`MAX_RETRIES`, `DEFAULT_PORT`)
   - Interfaces: PascalCase with `I` prefix optional (`Message` or `IMessage`)
   - Types: PascalCase (`CommandResult`, `EventType`)

3. **File Organization**
   - One class/interface per file (except closely related types)
   - Group related functionality in modules
   - Use index.ts for clean exports

### Error Handling

1. **Use Custom Error Classes**

```typescript
class IRCConnectionError extends Error {
  constructor(message: string, public code?: string) {
    super(message);
    this.name = 'IRCConnectionError';
  }
}
```

2. **Handle Errors Gracefully**
   - Always catch and log errors
   - Implement retry logic for network operations
   - Don't let the bot crash on single errors

3. **Logging Levels**
   - `error`: Critical failures requiring attention
   - `warn`: Issues that don't prevent operation
   - `info`: Important state changes and events
   - `debug`: Detailed operational information
   - `trace`: Very detailed debugging info

### Security Best Practices

1. **Credentials Management**
   - NEVER commit credentials to git
   - Use environment variables for sensitive data
   - Use `.env` files (gitignored)
   - Provide `.env.example` template

2. **Input Validation**
   - Sanitize all user input
   - Validate command arguments
   - Prevent command injection
   - Rate limit commands to prevent abuse

3. **Permissions**
   - Implement role-based access control
   - Verify user permissions before executing privileged commands
   - Log all administrative actions

## IRC-Specific Conventions

### Connection Management

1. **Reconnection Strategy**
   - Implement exponential backoff
   - Max retry attempts before giving up
   - Handle network failures gracefully

2. **Rate Limiting**
   - Respect IRC server rate limits (typically ~1 message per second)
   - Queue messages if necessary
   - Implement flood protection

### Message Handling

1. **Command Prefix**
   - Use configurable command prefix (e.g., `!`, `.`, `?`)
   - Support mentions as alternative trigger (`@botname command`)

2. **Command Structure**
   ```
   !command [subcommand] [arguments] [--flags]
   ```

3. **Response Patterns**
   - Direct replies for targeted responses
   - Channel messages for public information
   - Private messages for sensitive data
   - Notice for non-intrusive notifications

### Event Handlers

Common IRC events to handle:
- `registered`: Successfully connected
- `message`: Incoming message
- `join`: User/bot joined channel
- `part`: User/bot left channel
- `kick`: User was kicked
- `quit`: User disconnected
- `nick`: Nickname changed
- `error`: Connection error
- `close`: Connection closed

## Configuration Management

### Config Structure

```typescript
interface BotConfig {
  irc: {
    server: string;
    port: number;
    ssl: boolean;
    nick: string;
    username: string;
    realname: string;
    channels: string[];
    password?: string;
  };
  bot: {
    prefix: string;
    owners: string[]; // Admin nicknames
    commandTimeout: number;
    maxRetries: number;
  };
  logging: {
    level: string;
    file?: string;
  };
}
```

### Environment Variables

Required variables:
- `IRC_SERVER`: IRC server hostname
- `IRC_PORT`: IRC server port (default: 6667)
- `IRC_NICK`: Bot nickname
- `IRC_CHANNELS`: Comma-separated channel list
- `BOT_PREFIX`: Command prefix
- `LOG_LEVEL`: Logging level

## Testing Strategy

### Unit Tests

Test individual components in isolation:
- Command parsers
- Utility functions
- Configuration loaders
- Message formatters

### Integration Tests

Test bot behavior:
- Command execution flow
- Event handling
- Plugin integration
- Connection management

### Test Coverage Goals

- Critical paths: 100%
- Overall coverage: >80%
- All public APIs: 100%

### Mock IRC for Testing

Use mock IRC client for testing without real connections:

```typescript
const mockClient = {
  say: jest.fn(),
  join: jest.fn(),
  part: jest.fn(),
  // ... other methods
};
```

## Plugin System

### Plugin Interface

```typescript
interface BotPlugin {
  name: string;
  version: string;
  init(bot: IRCBot): Promise<void>;
  destroy(): Promise<void>;
  commands?: Command[];
  eventHandlers?: EventHandler[];
}
```

### Plugin Guidelines

1. Plugins should be self-contained
2. Declare all dependencies explicitly
3. Handle initialization and cleanup
4. Provide configuration options
5. Document commands and functionality

## Common Patterns

### Command Handler Pattern

```typescript
interface Command {
  name: string;
  aliases?: string[];
  description: string;
  usage: string;
  permissions?: string[];
  cooldown?: number;
  execute(context: CommandContext): Promise<CommandResult>;
}

interface CommandContext {
  client: IRCClient;
  message: IRCMessage;
  args: string[];
  flags: Record<string, string>;
}
```

### Event-Driven Architecture

Use event emitters for loose coupling:
- Core bot emits events
- Plugins/modules subscribe to events
- Allows dynamic plugin loading/unloading

## Debugging

### Debug Mode

Enable verbose logging:
```bash
LOG_LEVEL=debug npm run dev
```

### Common Issues

1. **Connection Issues**
   - Check server/port configuration
   - Verify SSL settings
   - Check firewall rules

2. **Authentication Failures**
   - Verify NickServ credentials
   - Check SASL configuration
   - Ensure nick is registered if required

3. **Rate Limiting**
   - Implement message queue
   - Add delays between messages
   - Monitor server notices

## Performance Considerations

1. **Memory Management**
   - Limit message history retention
   - Clean up old event listeners
   - Monitor memory usage in long-running instances

2. **Scalability**
   - Consider multi-server support
   - Implement channel-specific configurations
   - Use worker threads for heavy processing

## Documentation Requirements

### Code Documentation

1. **JSDoc for Public APIs**
```typescript
/**
 * Sends a message to an IRC channel
 * @param channel - Channel name (with # prefix)
 * @param message - Message content
 * @returns Promise resolving when message is sent
 * @throws {IRCConnectionError} If not connected
 */
async function sendMessage(channel: string, message: string): Promise<void>
```

2. **README Updates**
   - Keep installation instructions current
   - Document configuration options
   - Provide usage examples
   - Maintain changelog

3. **API Documentation**
   - Document all commands
   - Explain plugin API
   - Provide integration examples

## AI Assistant Guidelines

### When Working on This Codebase

1. **Always Read Before Modifying**
   - Review existing code structure
   - Understand current patterns
   - Check for similar implementations

2. **Maintain Consistency**
   - Follow existing code style
   - Use established patterns
   - Match naming conventions

3. **Test Your Changes**
   - Add tests for new features
   - Verify existing tests pass
   - Test edge cases

4. **Document As You Go**
   - Update JSDoc comments
   - Add inline comments for complex logic
   - Update README if needed

5. **Security First**
   - Validate all inputs
   - Never expose credentials
   - Consider rate limiting and abuse prevention

6. **Error Handling**
   - Implement proper error handling
   - Add logging for debugging
   - Don't crash the bot on errors

### Before Pushing Code

- [ ] Code compiles without errors
- [ ] All tests pass
- [ ] Linter passes
- [ ] No credentials committed
- [ ] Documentation updated
- [ ] Changes tested manually

## Useful Commands

```bash
# Development
npm run dev          # Run in development mode with auto-reload
npm run build        # Compile TypeScript
npm start            # Run production build

# Testing
npm test             # Run all tests
npm run test:watch   # Run tests in watch mode
npm run test:coverage # Generate coverage report

# Code Quality
npm run lint         # Run linter
npm run lint:fix     # Auto-fix linting issues
npm run format       # Format code with Prettier

# Utilities
npm run clean        # Clean build artifacts
npm run typecheck    # Run TypeScript compiler check
```

## Resources

### IRC Protocol
- [RFC 1459](https://tools.ietf.org/html/rfc1459) - IRC Protocol Specification
- [RFC 2812](https://tools.ietf.org/html/rfc2812) - IRC Client Protocol
- [Modern IRC Documentation](https://modern.ircdocs.horse/)

### Libraries
- [node-irc](https://github.com/martynsmith/node-irc)
- [irc-framework](https://github.com/kiwiirc/irc-framework)

### Best Practices
- IRC bot development guides
- Node.js best practices
- TypeScript guidelines

## Maintenance

### Regular Tasks

- Update dependencies monthly
- Review and merge security patches
- Monitor bot performance
- Check logs for errors
- Update documentation

### Versioning

Follow Semantic Versioning (SemVer):
- MAJOR: Breaking changes
- MINOR: New features (backward compatible)
- PATCH: Bug fixes

## Support & Contact

For questions or issues:
1. Check existing documentation
2. Review closed issues in GitHub
3. Create new issue with detailed description

---

**Last Updated**: 2025-11-23
**Version**: 1.0.0 (Initial Setup)
