# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

UIGen is an AI-powered React component generator with live preview. It uses Claude AI to generate React components through a chat interface, displaying them in real-time using a virtual file system (no files written to disk).

## Common Commands

### Development
```bash
npm run dev              # Start dev server with Turbopack
npm run dev:daemon       # Start dev server in background, logs to logs.txt
npm run build            # Build for production
npm run start            # Start production server
```

### Testing & Linting
```bash
npm test                 # Run Vitest tests
npm run lint             # Run ESLint
```

### Database
```bash
npm run setup            # Install deps + generate Prisma client + run migrations
npm run db:reset         # Reset database (WARNING: destroys all data)
npx prisma generate      # Generate Prisma client (output: src/generated/prisma)
npx prisma migrate dev   # Create and apply migrations
```

### Environment
- Optional: Add `ANTHROPIC_API_KEY` to `.env` for AI features
- Without API key, app uses a mock provider that returns static components
- JWT auth uses `JWT_SECRET` env var (defaults to "development-secret-key")

## Architecture

### Virtual File System (VFS)
The core architecture uses an in-memory file system (`src/lib/file-system.ts`):
- **VirtualFileSystem class**: Tree-based structure using nested Maps
- Files/directories stored as `FileNode` objects with path, name, type, content
- Serializes to JSON for database storage (Prisma `Project.data` field)
- Deserializes from JSON on load to reconstruct the tree structure
- All file operations (create, read, update, delete, rename) operate in memory

### AI Tool System
Claude AI generates components using two tools defined in `src/lib/tools/`:

1. **str_replace_editor** (`str-replace.ts`):
   - `view`: Display file contents with line numbers (supports view_range)
   - `create`: Create new files with automatic parent directory creation
   - `str_replace`: Replace exact string matches in files
   - `insert`: Insert text at specific line numbers

2. **file_manager** (`file-manager.ts`):
   - `rename`: Rename/move files (creates parent directories, updates all paths recursively)
   - `delete`: Delete files/directories (recursive for directories)

Both tools receive a `VirtualFileSystem` instance and operate on it directly.

### AI Generation Flow
1. Client sends messages + serialized VFS to `/api/chat/route.ts`
2. Server reconstructs VFS from serialized data
3. System prompt (`src/lib/prompts/generation.tsx`) instructs AI to:
   - Create React components with Tailwind CSS styling
   - Always create `/App.jsx` as the root component
   - Use `@/` import alias for non-library imports
4. Vercel AI SDK streams responses with tool calls
5. Tools modify VFS during generation
6. On completion, updated VFS is saved to database (authenticated users only)

### Mock Provider
When `ANTHROPIC_API_KEY` is not set (`src/lib/provider.ts`):
- `MockLanguageModel` provides a fallback that returns static components
- Simulates tool calls in multiple steps (create component, enhance, create App.jsx)
- Supports basic component types: counter, form, card
- Limited to 4 steps to prevent repetition

### Preview System
Real-time preview (`src/components/preview/PreviewFrame.tsx`):
1. Reads all files from VFS via `FileSystemContext`
2. Transforms JSX/TSX to browser-runnable code (`src/lib/transform/jsx-transformer.ts`):
   - Uses Babel standalone to transpile JSX to JS
   - Creates import maps with blob URLs for module resolution
   - Resolves `@/` aliases to blob URLs
   - Extracts CSS and injects Tailwind CDN
3. Generates sandboxed HTML with import maps
4. Renders in iframe with `srcdoc` (no real files needed)
5. Entry point discovery: looks for `/App.jsx`, `/App.tsx`, `/index.jsx`, etc.

### State Management
Two main React contexts (`src/lib/contexts/`):

1. **FileSystemContext** (`file-system-context.tsx`):
   - Manages client-side VFS instance
   - Provides CRUD operations for files/directories
   - Triggers preview refresh on changes
   - Syncs with server via chat API

2. **ChatContext** (`chat-context.tsx`):
   - Manages chat messages and streaming state
   - Handles AI SDK streaming integration
   - Coordinates with FileSystemContext for VFS updates

### Authentication
JWT-based auth (`src/lib/auth.ts`):
- Sessions stored in HTTP-only cookies (`auth-token`)
- 7-day expiration
- Protected with HS256 signing
- Middleware (`src/middleware.ts`) protects `/[projectId]` routes
- Anonymous users can use app but can't save projects

### Database Schema
Prisma with SQLite (`prisma/schema.prisma`):
- **User**: id, email, password (bcrypt), timestamps
- **Project**: id, name, userId (nullable), messages (JSON string), data (JSON string of VFS), timestamps
- Projects cascade delete when user is deleted
- Anonymous sessions tracked separately (`src/lib/anon-work-tracker.ts`)

### Next.js Structure
- App Router (Next.js 15)
- `/app/page.tsx`: Landing page (redirects to new project)
- `/app/[projectId]/page.tsx`: Main editor interface
- `/app/api/chat/route.ts`: Streaming chat endpoint (maxDuration: 120s)
- Dynamic route matches project IDs for multi-project support

## Key Patterns

### Import Alias Resolution
All non-library imports must use `@/` alias:
```jsx
import Calculator from '@/components/Calculator'  // ✓ Correct
import Calculator from './components/Calculator'  // ✗ Wrong
```

The transformer resolves `@/` to the VFS root and creates blob URLs.

### File Operations
Always operate on VFS, never real filesystem:
```typescript
// In tools
fileSystem.createFile('/components/Button.jsx', content)
fileSystem.updateFile('/App.jsx', newContent)
fileSystem.deleteFile('/old-component.jsx')
```

### Testing
- Vitest with jsdom environment
- Testing library for React components
- Tests located alongside source files in `__tests__/` directories
- Example: `src/components/chat/__tests__/ChatInterface.test.tsx`

## Important Notes

- **No HTML files**: App.jsx is the entry point, not index.html
- **Virtual FS only**: No files are written to disk during generation
- **Tailwind styling**: Use Tailwind classes, not inline styles
- **React 19**: Latest React features available (use hooks, no class components)
- **Turbopack**: Next.js dev server uses Turbopack for fast HMR
- **Prisma output**: Client generated to `src/generated/prisma/` (not default node_modules)
- **Node compat**: `node-compat.cjs` polyfills Node.js APIs for edge runtime compatibility
