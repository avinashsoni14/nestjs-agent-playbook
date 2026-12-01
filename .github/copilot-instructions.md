# Copilot Instructions — NestJS + MongoDB Service (Template)

## Repository Overview

This repository is a production NestJS-based TypeScript backend service for financial operations. Replace `<placeholders>` with your project's values.

- **Language Composition:** 99.7% TypeScript
- **Framework:** NestJS 10.x
- **Runtime:** Node.js 16-20, npm 8-10
- **Database:** MongoDB with Mongoose ORM (v6.11.5)
- **Key Technologies:**
  - TypeScript 5.6. 2 (strict mode, decorators enabled)
  - Bull 4.x (job queues with Redis)
  - Redis 4.x (caching, distributed locks)
  - Elasticsearch 8.9.0 (search, analytics)
  - AWS SDK 2.x (S3, Secrets Manager, Lambda, Batch)
  - An identity provider SDK (authentication)
  - Passport & JWT (authentication/authorization)
  - Jest 29.x with SWC (fast testing)

## Build & Development Commands

### Initial Setup
```bash
# Install yarn globally if not present
npm install -g yarn

# Install dependencies (ALWAYS run this first)
yarn install

# Config file is auto-created from config. example.json via prepare script
```

### Development Workflow
```bash
# Start development server (uses AWS_SDK_LOAD_CONFIG=1 NODE_ENV=dev)
yarn start:dev

# Force update config from the config store before starting
yarn start:dev:force

# Debug mode with inspector
yarn start:debug

# Production build (prebuild cleans dist folder automatically)
yarn build

# Start production server
yarn start: prod
```

### Testing
```bash
# Run unit tests (ALWAYS uses a fixed TZ)
yarn test

# Run tests with coverage report
yarn test:cov

# Watch mode for development
yarn test:watch

# E2E tests
yarn test:e2e

# CI mode (generates JSON report)
yarn test:ci
```

### Code Quality
```bash
# Run ESLint and auto-fix issues
yarn lint

# Lint only changed lines (used in pre-commit hook)
yarn lint:diff

# Lint for CI (checks against origin/master)
yarn lint:diff:ci

# Format all code with Prettier
yarn format

# Spell check staged TypeScript files
yarn spellcheck

# Generate route mappings (auto-run in prestart hooks)
yarn generate:routes
```

### CRITICAL:  Git Hooks (Automatic via Husky)

**Pre-commit Hook** (`.husky/pre-commit`) runs: 
1. Branch name validation (`validate-branch-name`)
2. Spell check on staged `.ts` files
3. Lint-staged (ESLint + Prettier on changed files)
4. `yarn lint:diff` - lint only changed lines vs master
5. Gitleaks - secret scanning (auto-installs if missing)

**Pre-push Hook** (`.husky/pre-push`) runs:
- All unit tests must pass before push

**Commit Message Validation:**
- Must follow Conventional Commits format
- Enforced by commitlint (`.commitlintrc.json`)
- Examples:  `feat:`, `fix:`, `refactor:`, `chore:`, etc.

**Custom ESLint Rules** (`.eslint-rules/`):
- `inconsistent-mongoose-type-declaration` - warns on mismatch between TypeScript optional (`?: `) and Mongoose `required` field
- `ban-legacy-logger` - error on the deprecated logger (use the structured `AppLoggerService` instead)
- `enforce-cron-job-decorator` - error if cron jobs missing decorator
- `ban-only-find-deps` - warns on unnecessary service imports for read-only queries

## Project Architecture

### Directory Structure
```
<your-service>/
├── . github/
│   └── workflows/           # CI/CD pipelines
├── . husky/                  # Git hooks (pre-commit, pre-push)
├── config/                  # Environment configuration
├── eslint-rules/           # Custom ESLint plugin
├── scripts/                # Build and utility scripts
│   ├── sync-dev-config.js  # Config store sync
│   ├── lint-diff.sh        # Lint changed lines only
│   ├── lint-diff-ci.sh     # CI lint script
│   └── test-setup.sh       # Test environment setup
├── src/
│   ├── main.ts             # Application entry point
│   ├── app.ts              # App initialization (Express setup, Swagger, etc.)
│   ├── app.module.ts       # Root NestJS module
│   ├── constants.ts        # Global constants (cron flags, env vars)
│   ├── cluster.service.ts  # Cluster management for performance
│   ├── [100+ feature modules]/
│   │   ├── *. controller.ts     # HTTP request handlers
│   │   ├── *.service.ts        # Business logic layer
│   │   ├── *.dao.ts            # Data Access Objects (MongoDB queries)
│   │   ├── *.dto.ts            # Data Transfer Objects (validation)
│   │   ├── *.schema.ts         # Mongoose schema definitions
│   │   ├── *.interface.ts      # TypeScript interfaces
│   │   ├── *.enum.ts           # Enumerations
│   │   ├── *.job.ts            # Background jobs (Bull queues)
│   │   ├── *. guard.ts          # Route guards (auth, roles)
│   │   ├── *.interceptor.ts    # Request/response interceptors
│   │   ├── *.pipe.ts           # Validation pipes
│   │   └── *.spec.ts           # Unit tests
│   ├── shared/             # Cross-cutting concerns
│   │   ├── utils/          # Utility functions
│   │   ├── types/          # Shared TypeScript types
│   │   ├── decorators/     # Custom decorators
│   │   └── interfaces/     # Shared interfaces
│   ├── lib/                # Custom libraries
│   ├── types/              # Global type definitions
│   └── clients/            # External service clients (SQS, etc.)
├── test/                   # E2E test files
├── Dockerfile              # Production container
├── docker-compose. yml      # Local development services
├── package.json            # Dependencies and scripts
├── tsconfig. json           # TypeScript configuration
├── jest.config.js          # Jest test configuration
├── eslint. config.js        # ESLint 9. x flat config
├── . prettierrc             # Code formatting rules
└── nest-cli.json           # NestJS CLI config
```

### Key Configuration Files

**TypeScript (`tsconfig.json`):**
- Target: ES2018
- Strict mode enabled
- Decorators:  `experimentalDecorators: true`, `emitDecoratorMetadata: true`
- Module:  CommonJS
- Custom type roots: `./node_modules/@types`, `./src/types`

**ESLint (`eslint.config.js`):**
- Flat config format (ESLint 9.x)
- Custom local rules from `eslint-rules/`
- Restrictions: no `src/**` imports (use relative paths), await-thenable enforcement
- Special rules for `.spec.ts` files (e.g., no `new Date()` without args in tests)

**Jest (`jest.config.js`):**
- Uses SWC for fast TypeScript compilation
- Coverage thresholds: branches 21%, functions 21%, lines 28%, statements 31%
- Excludes:  `*.module.ts`, `*.controller.ts`, `*.dao.ts`, `*.dto.ts`, `*.schema.ts`, etc. 
- Environment variable: `TZ=<your-timezone>` (ALWAYS set for tests)
- DAO tests: controlled by `DAO_TESTS_ENABLED=true` env var

**Prettier (`.prettierrc`):**
- Single quotes
- Trailing commas:  all
- Tab width: 4 spaces

### Module Structure Pattern

Each module typically contains:

-   `*.module.ts` - NestJS module definition
-   `*.controller.ts` - API endpoints (excluded from test coverage)
-   `*.service.ts` - Business logic
-   `*.dao.ts` - Database access layer (excluded from test coverage)
-   `*.dto.ts` - Data transfer objects (excluded from coverage)
-   `*.schema.ts` - Mongoose schemas (excluded from coverage)
-   `*.spec.ts` - Unit tests

### Module Organization Pattern

Each feature module follows this structure:
```typescript
// example. module.ts
@Module({
  imports: [MongooseModule. forFeature([{ name: Example.name, schema: ExampleSchema }])],
  controllers: [ExampleController],
  providers: [ExampleService, ExampleDao],
  exports: [ExampleService],
})
export class ExampleModule {}
```

**Responsibilities:**
- **Controllers:** Handle HTTP requests, validate input via DTOs, delegate to services
- **Services:** Implement business logic, orchestrate DAOs and external services
- **DAOs:** Encapsulate database queries, return typed results
- **DTOs:** Define input/output shapes with class-validator decorators
- **Schemas:** Define MongoDB collections with Mongoose decorators

## Mandatory Coding Standards

### 1. Type Safety & Domain Modeling (NON-NEGOTIABLE)

**Rule:** NEVER use `any` type. Use TypeScript's type system to make illegal states unrepresentable.

#### Basic Type Safety

```typescript
// WRONG - defeats TypeScript's purpose
function processData(input: any): any {
  return input.value;
}

// CORRECT - explicit types
interface DataInput {
  value: string;
  metadata?: Record<string, unknown>;
}

function processData(input: DataInput): string {
  return input.value;
}

// If type is truly unknown, use `unknown` and narrow it
function parseJson(json: string): unknown {
  return JSON.parse(json);
}

const data = parseJson('{"name": "John"}');
if (typeof data === 'object' && data !== null && 'name' in data) {
  console.log(data.name); // Type-safe after narrowing
}
```

#### Discriminated Unions for Complex States

```typescript
// Use discriminated unions for state machines
type ApiResponse<T> =
  | { success: true; data: T }
  | { success: false; error: ErrorDetails };

function handleResponse<T>(response: ApiResponse<T>): void {
  if (response.success) {
    console.log(response.data); // TypeScript knows `data` exists
  } else {
    console.error(response.error); // TypeScript knows `error` exists
  }
}

// Complex state example
type UserStatus =
  | { kind: 'active'; lastLogin: Date }
  | { kind: 'blocked'; reason: string; blockedAt: Date }
  | { kind: 'pending'; verificationToken: string };

function getMessage(status: UserStatus): string {
  switch (status.kind) {
    case 'active':
      return `Last login: ${status.lastLogin.toISOString()}`;
    case 'blocked':
      return `Blocked: ${status.reason}`;
    case 'pending':
      return 'Verification pending';
    default:
      const _exhaustive: never = status;
      throw new Error(`Unhandled status: ${_exhaustive}`);
  }
}
```

**When reviewing:**
- If you see `any`, immediately suggest proper types
- If type is truly unknown, use `unknown` and narrow it
- Suggest branded types for: IDs, emails, tokens, phone numbers, currency codes
- Use discriminated unions for: API responses, state machines, error handling
- Combine both patterns when domain models have both identity and state

---

### 2. Immutability Everywhere

**Rule:** NEVER mutate objects in place. Always create new objects.

```typescript
// WRONG - mutates in place
function updateUser(user:  User, newEmail: string): void {
  user.email = newEmail; // MUTATION!
  user.updatedAt = new Date();
}

// CORRECT - returns new object
type User = Readonly<{
  id: string;
  email: string;
  createdAt: Date;
}>;

function updateUser(user: User, newEmail: string): User {
  return {
    ... user,
    email: newEmail,
    updatedAt: new Date(),
  };
}

// WRONG - mutates array
function addItem(items: Item[], newItem: Item): Item[] {
  items.push(newItem); // MUTATION!
  return items;
}

// CORRECT - creates new array
function addItem(items: readonly Item[], newItem: Item): readonly Item[] {
  return [...items, newItem];
}

// WRONG - mutates nested object
function updateAddress(user: User): void {
  user.address. city = 'New York'; // MUTATION! 
}

// CORRECT - deep clone
function updateAddress(user:  User, newCity: string): User {
  return {
    ... user,
    address: {
      ...user.address,
      city: newCity,
    },
  };
}
```

**When reviewing:** Reject any code that mutates DTOs, entities, or input parameters. 

---

### 3. Prefer `const` Over `let`

**Rule:** Use `const` for all variables that don't need reassignment.  Use functional patterns to eliminate `let`.

```typescript
// WRONG - unnecessary let
let total = 0;
for (let item of items) {
  total += item.price;
}

// CORRECT - use reduce
const total = items. reduce((sum, item) => sum + item.price, 0);

// WRONG - accumulating with let
let result = [];
for (let i = 0; i < users.length; i++) {
  if (users[i].active) {
    result.push(users[i]. name);
  }
}

// CORRECT - use filter and map
const result = users
  . filter(u => u.active)
  .map(u => u.name);

// WRONG - conditional assignment with let
let status;
if (age >= 18) {
  status = 'adult';
} else {
  status = 'minor';
}

// CORRECT - ternary or function
const status = age >= 18 ? 'adult' : 'minor';
```

**When reviewing:** Suggest refactoring `let` to `const` with functional alternatives (map, filter, reduce).

---

### 4. Function Parameter Limit (Max 2)

**Rule:** If a function needs more than 2 parameters, create a custom type or interface.

```typescript
// WRONG - too many parameters
function createUser(
  name: string,
  email: string,
  age: number,
  role: string,
  department: string,
  isActive: boolean
): User {
  // ...
}

// CORRECT - use interface
interface CreateUserParams {
  name: string;
  email: string;
  age: number;
  role: string;
  department: string;
  isActive: boolean;
}

function createUser(params: CreateUserParams): User {
  // ...
}

// ALSO CORRECT - for simple cases, use object destructuring
function createUser({ name, email, age, role }: CreateUserParams): User {
  // ...
}
```

**When reviewing:** Count parameters.  If > 2, suggest creating a named type/interface.

---

### 5. Branch Prediction & Exhaustiveness

**Rule:** Handle ALL possible branches.  Use TypeScript's exhaustive checking for switch statements.

```typescript
// WRONG - missing branch
type Status = 'pending' | 'approved' | 'rejected';

function getMessage(status: Status): string {
  if (status === 'pending') return 'Waiting... ';
  if (status === 'approved') return 'Success!';
  // Missing 'rejected' case!
  return ''; // Silent bug
}

// CORRECT - exhaustive switch
function getMessage(status: Status): string {
  switch (status) {
    case 'pending': 
      return 'Waiting... ';
    case 'approved': 
      return 'Success!';
    case 'rejected':
      return 'Denied';
    default:
      // TypeScript error if new status added but not handled
      const _exhaustive: never = status;
      throw new Error(`Unhandled status: ${_exhaustive}`);
  }
}

// BETTER - use discriminated unions
type Result =
  | { status: 'pending'; estimatedTime: number }
  | { status: 'approved'; approvedBy: string }
  | { status: 'rejected'; reason: string };

function getMessage(result: Result): string {
  switch (result.status) {
    case 'pending':
      return `Waiting... ~${result.estimatedTime}s`;
    case 'approved':
      return `Approved by ${result.approvedBy}`;
    case 'rejected':
      return `Rejected: ${result.reason}`;
  }
}
```

**When reviewing:** Check that all enum/union cases are handled. Suggest adding `never` checks. 

---

### 6. Pure Functions & Unit Tests

**Rule:** Prefer pure functions (same input → same output, no side effects). Write unit tests for all pure functions.

```typescript
// PURE - easy to test, no dependencies
function calculateDiscount(price: number, percentage: number): number {
  return price * (percentage / 100);
}

// Test is trivial: 
expect(calculateDiscount(100, 10)).toBe(10);

// IMPURE - depends on external state
class DiscountService {
  private currentRate: number = 10;

  calculate(price: number): number {
    return price * (this.currentRate / 100); // State dependency!
  }
}

// REFACTORED - extract pure logic
class DiscountService {
  private currentRate: number = 10;

  calculate(price: number): number {
    return this.calculateWithRate(price, this.currentRate);
  }

  // Pure function - easy to test
  private calculateWithRate(price: number, rate: number): number {
    return price * (rate / 100);
  }
}
```

**When reviewing:** Identify opportunities to extract pure functions.  Suggest unit tests for them.

---

### 7. MongoDB Schema Standards

**Rule:** ALWAYS use `@Schema({ timestamps: true })`. NEVER manually add `createdAt`/`updatedAt` fields.

```typescript
// WRONG - manual timestamp fields
@Schema()
export class User {
  @Prop({ required: true })
  name: string;

  @Prop()
  createdAt: Date; // DON'T DO THIS!

  @Prop()
  updatedAt: Date; // DON'T DO THIS! 
}

// CORRECT - automatic timestamps
@Schema({ timestamps: true })
export class User {
  @Prop({ required: true })
  name: string;

  // createdAt and updatedAt added automatically by Mongoose
}

// When creating documents, DON'T pass timestamps:
// WRONG
await userDao.create({
  name: 'John',
  createdAt: new Date(), // Unnecessary! 
});

// CORRECT
await userDao.create({
  name: 'John',
  // timestamps handled automatically
});
```

**When reviewing:** Check all new schemas have `{ timestamps: true }` and no manual timestamp fields.

---

### 8. Stateless Services

**Rule:** Services should be stateless. No mutable class fields (except config). Functions should not remember things between calls.

```typescript
// WRONG - stateful service
@Injectable()
export class TokenService {
  private lastToken: string; // State between calls! 

  generate(userId: string): string {
    this.lastToken = uuid();
    return this.lastToken;
  }

  getLastToken(): string {
    return this.lastToken; // Depends on previous calls!
  }
}

// CORRECT - stateless service
@Injectable()
export class TokenService {
  generate(userId: string): string {
    return uuid(); // Pure, no state
  }
}

// WRONG - in-memory cache as class field
@Injectable()
export class UserService {
  private cache: Map<string, User> = new Map(); // Shared state!

  async getUser(id: string): Promise<User> {
    if (this.cache.has(id)) return this.cache.get(id);
    const user = await this.userDao.findById(id);
    this.cache.set(id, user);
    return user;
  }
}

// CORRECT - use proper caching layer
@Injectable()
export class UserService {
  constructor(
    private userDao: UserDao,
    @Inject(CACHE_MANAGER) private cacheManager: Cache
  ) {}

  async getUser(id: string): Promise<User> {
    const cached = await this.cacheManager.get<User>(`user:${id}`);
    if (cached) return cached;
    
    const user = await this.userDao.findById(id);
    await this.cacheManager. set(`user:${id}`, user, { ttl: 300 });
    return user;
  }
}
```

**When reviewing:** Flag mutable class fields. Ensure services don't maintain state between requests.

---

### 9. Defensive Programming & Null Checks (No Custom Error Types)

**Rule:** Check for null/undefined/empty explicitly. Don't throw custom errors for expected failure cases. Use NestJS exceptions in controllers, ServerError in services. Handle edge cases gracefully with early returns.

```typescript
// CORRECT - explicit null checks and early returns
async function processUser(userId: string): Promise<void> {
  const user = await userDao.findById(userId);
  if (!user) {
    this.logger.warn('User not found, skipping processing', { userId });
    throw new Error(`User with ${userId} not found!`)
  }
  
  // Continue with user processing
  await this.updateUserStatus(user);
}

// WRONG - assuming array has elements
function getFirstTransaction(transactions: Transaction[]): Transaction {
  return transactions[0]; // Can be undefined!
}

// CORRECT - check array length first
function getFirstTransaction(transactions: Transaction[]): Transaction | null {
  if (!transactions || transactions.length === 0) {
    return null;
  }
  return transactions[0];
}
```

**When reviewing:**
- Check for explicit null/undefined checks before using values
- Verify array length checks before accessing elements (if (!items || items.length === 0))
- Ensure early returns prevent nested if statements
- Services throw ServerError for business logic failures

---

### 10. Read-Only DAO Pattern

**Rule:** For read-only operations (findById, find, etc.), use Read-Only DAOs from `DataAccessModule`. Don't import entire services just for queries.

**Available Read-Only DAOs** (exported from `src/data-access/data-access.module.ts`):
- Example: `UserDaoReadOnly`

These DAOs use the **SECURE_CONNECTION** (encrypted MongoDB connection) and extend `BaseDaoReadOnly<T>`.

```typescript
// WRONG - importing heavy service for a simple query
@Injectable()
export class ReportService {
  constructor(
    private userService: UserService, // Heavy dependency with business logic!
    private employerService: EmployerService, // Heavy!
    private departmentService: DepartmentService, // Heavy!
  ) {}

  async generateReport(userId: string): Promise<Report> {
    const user = await this.userService.findById(userId); // Just a read!
    const employer = await this.employerService.findById(user.employerId); // Just a read!
    // ...
  }
}

// CORRECT - use Read-Only DAOs
@Injectable()
export class ReportService {
  constructor(
    private readonly userDaoReadOnly: UserDaoReadOnly, // Lightweight!
    private readonly employerDaoReadOnly: EmployerDaoReadOnly, // Lightweight!
    private readonly departmentDaoReadOnly: DepartmentDaoReadOnly, // Lightweight!
  ) {}

  async generateReport(userId: string): Promise<Report> {
    const user = await this.userDaoReadOnly.findByIdOrThrow(userId);
    const employer = await this.employerDaoReadOnly.findById(user.employerId);
    // ...
  }
}

// BaseDaoReadOnly provides these methods:
// - findById(id: string): Promise<T | null>
// - findByIds<Field>(ids: string[], projections?: Field[]): Promise<Pick<T, Field>[]>
// - findByIdOrThrow(id: string): Promise<T> // Throws ServerError if not found
// - find<Field>(filter: FilterQuery<T>, projection?: ProjectionType<T>): Promise<Array<Pick<T, Field>>>
```

**If a Read-Only DAO doesn't exist for your entity:**

1. Create the DAO extending `BaseDaoReadOnly<T>`:

```typescript
// filepath: src/data-access/daos/my-entity-dao-read-only.ts
import { BaseDaoReadOnly } from './base-dao-read-only';
import { InjectModel } from '@nestjs/mongoose';
import { MongooseConnection } from '../../constants';
import { Model } from 'mongoose';
import { Injectable } from '@nestjs/common';
import { MyEntity } from '../../my-module/schemas/my-entity.schema';

@Injectable()
export class MyEntityDaoReadOnly extends BaseDaoReadOnly<MyEntity> {
    constructor(
        @InjectModel(MyEntity.name, MongooseConnection.SECURE_CONNECTION)
        private myEntityModel: Model<MyEntity>,
    ) {
        super(myEntityModel);
    }
}
```

2. Register it in `DataAccessModule`:

```typescript
// filepath: src/data-access/data-access.module.ts
@Global()
@Module({
    imports: [
        MongooseModule.forFeature(
            [
                // ...existing schemas...
                { name: MyEntity.name, schema: MyEntitySchema },
            ],
            MongooseConnection.SECURE_CONNECTION,
        ),
    ],
    providers: [
        // ...existing providers...
        MyEntityDaoReadOnly,
    ],
    exports: [
        // ...existing exports...
        MyEntityDaoReadOnly,
    ],
})
export class DataAccessModule {}
```

**When reviewing:** 
- If a service is imported just for `findById`/`find`, suggest using the corresponding Read-Only DAO
- Check if the Read-Only DAO exists in `DataAccessModule` - if not, suggest creating it
- Read-Only DAOs are **@Global()** - no need to import `DataAccessModule` in feature modules

**Example:** `ReportService` correctly uses `UserDaoReadOnly`:

```typescript
@Injectable()
export class ReportService {
    constructor(
        private readonly reportDao: ReportDao,
        private readonly userDaoReadOnly: UserDaoReadOnly, // Read-only DAO
        // ... other dependencies
    ) {}
    
    private async loadReportPreChecks(ctx: { userId: string }) {
        const user = await this.userDaoReadOnly.findByIdOrThrow(userId);
        // Just reading user data - no business logic needed
    }
}
```
---

## Code Review Checklist (Non-Negotiable)

### Every PR Must Answer:
1. Can this function be pure? 
2. Is mutation necessary?  (It rarely is)
3. Are side effects explicit?
4. Could types prevent this bug?
5. Does this logic depend on NestJS when it doesn't have to?

### Security Critical Issues (PRIORITY 1)
- [ ] No hardcoded secrets, API keys, or credentials
- [ ] No SQL injection vulnerabilities (use parameterized queries)
- [ ] No XSS vulnerabilities (sanitize all user inputs)
- [ ] Input validation on ALL endpoints (class-validator DTOs)
- [ ] Authentication and authorization properly enforced
- [ ] Error messages don't leak sensitive information
- [ ] Passwords are hashed (never stored in plaintext)
- [ ] JWTs validated and not expired
- [ ] CORS configured appropriately

### Performance Red Flags (PRIORITY 2)
- [ ] No N+1 query problems (use batch queries with `$in` or `Promise.all`)
- [ ] No inefficient loops (O(n²) or worse)
- [ ] Database queries use proper indexes
- [ ] Resources properly cleaned up (connections, subscriptions)
- [ ] Expensive operations are cached
- [ ] No synchronous operations blocking event loop
- [ ] Large data sets use pagination
- [ ] Memory leaks prevented (event listeners removed)

### Logging & Observability (PRIORITY 3)
- [ ] Use the structured **AppLoggerService** (NOT the deprecated legacy logger)
- [ ] Critical errors use `logger.error()` with context
- [ ] Sentry usage: 
  - `Sentry.captureMessage()` for FYI events
  - `Sentry.captureException()` for actual errors
  - Always include context:  `{ extra: { userId, operation, ...  } }`
- [ ] Logs include enough context for debugging: 
  ```typescript
  // BAD
  logger.error('Error occurred');
  
  // GOOD
  logger.error('Failed to process payment', {
    userId: user.id,
    transactionId: tx.id,
    amount: tx.amount,
    error: error.message,
    stack: error.stack,
  });
  ```
- [ ] Additional logs suggested where they'd help production debugging

### Code Quality Essentials (PRIORITY 4)
- [ ] Functions are focused and single-purpose
- [ ] Clear, descriptive naming (no `data`, `temp`, `x`)
- [ ] Proper error handling (no silent failures)
- [ ] No commented-out code
- [ ] TODOs have issue numbers or are resolved
- [ ] Magic numbers extracted to named constants

### Readability Improvements
Always suggest refactoring for clarity: 

```typescript
// Instead of: 
if (user.email && user.email.includes('@') && user.email.length > 5) {
  submitButton.enabled = true;
} else {
  submitButton.enabled = false;
}

// Consider:
function isValidEmail(email: string): boolean {
  return !! email && email.includes('@') && email.length > 5;
}

submitButton.enabled = isValidEmail(user.email);
```

---

## NestJS-Specific Best Practices

### Module Organization
```typescript
// Feature module structure
@Module({
  imports: [
    MongooseModule.forFeature([{ name: User.name, schema: UserSchema }]),
    EmailModule,
  ],
  controllers: [UserController],
  providers: [UserService, UserDao],
  exports: [UserService], // Only export what's needed
})
export class UserModule {}
```

### Controllers (Keep Thin, But Can Orchestrate)

**Rule:** Controllers handle HTTP concerns ONLY. Business logic, calculations, validations, and data transformations MUST live in services. Sometimes, Controllers can orchestrate multiple services to reduce dependencies.

```typescript
// Delegate to services
@Controller('users')
@UseGuards(JwtAuthGuard)
export class UserController {
  constructor(private readonly userService: UserService) {}

  @Post()
  @UsePipes(new ValidationPipe({ transform: true, whitelist: true }))
  async create(@Body() dto: CreateUserDto): Promise<UserResponseDto> {
    return this.userService.create(dto);
  }
}
```

### DTOs and Validation
```typescript
// Use class-validator decorators
export class CreateUserDto {
  @IsString()
  @IsNotEmpty()
  @Length(2, 50)
  name: string;

  @IsEmail()
  @Transform(({ value }) => value.toLowerCase())
  email: string;

  @IsString()
  @MinLength(8)
  @Matches(/^(? =.*[a-z])(?=.*[A-Z])(?=.*\d)/, {
    message: 'Password must contain uppercase, lowercase, and number',
  })
  password: string;

  @IsOptional()
  @IsEnum(UserRole)
  role?: UserRole;
}
```

### Database Queries (TypeORM/Mongoose)
```typescript
// Use repositories/DAOs, not direct model access
@Injectable()
export class UserDao {
  constructor(
    @InjectModel(User.name) private userModel: Model<UserDocument>
  ) {}

  async findById(id: string): Promise<User | null> {
    return this.userModel.findById(id).lean().exec();
  }

  // Use transactions for multi-step operations
  async createUserWithProfile(
    userData: CreateUserDto,
    profileData: CreateProfileDto
  ): Promise<User> {
    const session = await this.userModel.startSession();
    session.startTransaction();
    
    try {
      const user = await this.userModel. create([userData], { session });
      await this.profileModel.create([{ ...profileData, userId: user[0]._id }], { session });
      await session.commitTransaction();
      return user[0];
    } catch (error) {
      await session.abortTransaction();
      throw error;
    } finally {
      session. endSession();
    }
  }
}
```

---

## Subtle Bug Patterns to Catch

### 1. Promises handling inefficiently
```typescript
// WRONG - Promise. all not used
for (const id of userIds) {
  await userService.delete(id); // Sequential!  Slow!
}

// CORRECT - parallel execution
await Promise.all(userIds.map(id => userService.delete(id)));
```

### 2. MongoDB Query Pitfalls
```typescript
// WRONG - modifies Mongoose document
const user = await UserModel.findOne({ id });
user.name = 'New Name'; // Mongoose tracks changes
await user.save(); // Can have side effects!

// CORRECT - explicit update
await UserModel.updateOne(
  { _id: id },
  { $set: { name: 'New Name' } }
);

// WRONG - forgot . lean()
const users = await UserModel.find({ active: true }); // Returns Mongoose documents (heavy)

// CORRECT - use .lean() for read-only
const users = await UserModel.find({ active: true }).lean(); // Returns plain objects
```

### 3. Race Conditions
```typescript
// WRONG - race condition
async function incrementCounter(userId: string): Promise<void> {
  const user = await UserModel.findById(userId);
  user.counter += 1; // Another request could modify this!
  await user.save();
}

// CORRECT - atomic operation
async function incrementCounter(userId: string): Promise<void> {
  await UserModel.updateOne(
    { _id: userId },
    { $inc: { counter: 1 } }
  );
}
```

### 4. Memory Leaks from Event Listeners
```typescript
// WRONG - listener never removed
@Injectable()
export class NotificationService {
  constructor(private eventEmitter: EventEmitter2) {
    this.eventEmitter. on('user.created', this.handleUserCreated);
  }

  private handleUserCreated(user: User): void {
    // ... 
  }
}

// CORRECT - cleanup in onModuleDestroy
@Injectable()
export class NotificationService implements OnModuleDestroy {
  constructor(private eventEmitter: EventEmitter2) {
    this.eventEmitter.on('user.created', this.handleUserCreated);
  }

  onModuleDestroy(): void {
    this.eventEmitter.off('user.created', this.handleUserCreated);
  }

  private handleUserCreated(user: User): void {
    // ...
  }
}
```

### 5. Error Context Loss
```typescript
// WRONG - loses context
try {
  await processPayment(transaction);
} catch (error) {
  logger.error('Payment failed'); // No context! 
  throw error;
}

// CORRECT - preserve context
try {
  await processPayment(transaction);
} catch (error) {
  const context = {
    transactionId:  transaction.id,
    userId: transaction.userId,
    amount: transaction.amount,
    operation: 'processPayment',
  };
  
  logger.error('Payment processing failed', {
    ... context,
    error: error. message,
    stack: error.stack,
  });
  
  Sentry.captureException(error, { extra: context });
  
  throw error;
}
```

### 6. String Comparison Case Sensitivity
```typescript
// WRONG - case sensitive
if (user.status === 'Active') { } // Fails if 'active' or 'ACTIVE'

// CORRECT - normalize or use enum
enum UserStatus {
  ACTIVE = 'ACTIVE',
  INACTIVE = 'INACTIVE',
}

if (user.status. toUpperCase() === UserStatus.ACTIVE) { }

// BETTER - use enum from the start
@Prop({ enum: UserStatus, required: true })
status: UserStatus;
```

### 7. Floating Point Precision

**Rule:** ALWAYS use your project's money-rounding helper (here called `roundToXDigits`) when performing arithmetic operations with currency/decimal values. Never rely on JavaScript's native floating point arithmetic for financial calculations.

```typescript
// WRONG - precision issues
const total = 0.1 + 0.2; // 0.30000000000000004
const balanceDue = invoiceAmount - amountPaid - creditsApplied; // Precision errors!

// WRONG - rounding without utility
const rounded = Math.round(total * 100) / 100; // Error-prone, inconsistent

// CORRECT - use roundToXDigits for all arithmetic
import { roundToXDigits } from '<your-shared-utils>';
import { TWO } from '../shared/constants/general-constants';

const total = roundToXDigits(0.1 + 0.2, TWO); // 0.3
const balanceDue = roundToXDigits(invoiceAmount - amountPaid - creditsApplied, TWO);

// CORRECT - clamp and round derived amounts
export const getOutstandingAmount = (invoice: Invoice): number => {
    const paid = sumPayments(invoice.payments);
    const committed = sumCommitments(invoice.commitments);
    return roundToXDigits(
        Math.min(Math.max(committed - paid, 0), Math.max(invoice.amount - paid, 0)),
        TWO, // Always round to 2 decimal places for currency
    );
};

// CORRECT - round both sides before comparing
const availableAmount = roundToXDigits(balances.get(accountId) ?? 0, TWO);
const requiredAmount = roundToXDigits(payment.amount, TWO);

if (availableAmount < requiredAmount) {
    throw new Error(`Insufficient funds. Required: ${requiredAmount}, Available: ${availableAmount}`);
}

// CORRECT - use for subtraction/addition chains
allocationMap.set(accountId, {
    allocatedAmount: roundToXDigits(current.allocatedAmount + paymentAmount, TWO),
    unallocatedAmount: roundToXDigits(current.unallocatedAmount - paymentAmount, TWO),
});
```

#### When to use roundToXDigits:

After ANY arithmetic operation (+, -, *, /)
Before comparisons involving currency (>, <, >=, <=, ===)
Before storing amounts in database or returning from functions
When accumulating amounts in reduce/map operations
After using Math.min(), Math.max(), or Math.abs()

#### When reviewing:

Flag any arithmetic operations (+, -, *, /) without roundToXDigits
Check comparisons with decimal/currency values are using rounded values
Ensure currency values returned from functions are rounded
Verify TWO constant is used instead of hardcoded 2 for decimal places

### 8. Array Mutation Methods
```typescript
// WRONG - mutates original
const sorted = items.sort();
const reversed = items.reverse();

// CORRECT - create new array
const sorted = [...items].sort();
const reversed = [... items].reverse();

// WRONG - modifies original
function removeFirst(arr: string[]): string[] {
  arr.shift(); // MUTATION!
  return arr;
}

// CORRECT - return new array
function removeFirst(arr: readonly string[]): readonly string[] {
  return arr.slice(1);
}
```

### 9. Unhandled Promise Rejections
```typescript
// WRONG - fire and forget
userService.sendWelcomeEmail(user.email); // Unhandled if it fails!

// CORRECT - await or handle
await userService.sendWelcomeEmail(user.email);

// Or if truly fire-and-forget:
userService. sendWelcomeEmail(user.email)
  .catch(error => {
    logger.error('Failed to send welcome email', {
      userId: user.id,
      error: error.message,
    });
  });
```

---

## CI/CD & GitHub Workflows

### Main CI Pipeline (`.github/workflows/ci.yml`)
- **Triggers:** Push to `master`, PRs to `master`
- **Skips:** Hotfix branches, revert branches
- **Steps:**
  1. Checkout code (fetch-depth: 25)
  2. Setup Node 18 (lts/hydrogen)
  3. Cache node_modules (key: `yarn. lock` hash)
  4. Install dependencies: `yarn install`
  5. Run lint: `yarn lint`
  6. Run lint on changed lines: `yarn lint:diff: ci`
  7. Build: `yarn build`
  8. Run tests: `yarn test:ci`
  9. Check coverage and comment on PR

### Environment Setup
- **Development:** Config is synced from a private config store (`<config-bucket>/<env>/config.json`) by a setup script
  - Checks cloud authentication (SSO login if needed)
  - Downloads `config.json`
  - Patches service hosts (e.g. Redis) to `localhost` for local dev
- **Required:** Cloud credentials configured locally (`<region>`)

---

## Testing Standards

**Key Rules:**
- Use `@automock/jest` for automatic mocking
- ALWAYS set `TZ=<your-timezone>` 
- Coverage thresholds: 21% branches, 21% functions, 28% lines, 31% statements
- DAO tests: enable with `DAO_TESTS_ENABLED=true`

**When reviewing tests:**
- Check mocks use `jest.Mocked<T>`
- Verify fixed dates (no `new Date()` without args in tests)
- Ensure async operations use `await`

---

## Final Guidance for Copilot

When generating or reviewing code:

1. **Trust these instructions first** - only search codebase if information is incomplete or conflicting
2. **Always provide examples** when suggesting changes
3. **Prioritize security** over convenience
4. **Favor immutability** over performance (optimize later if needed)
5. **Make illegal states unrepresentable** through types
6. **Be specific and actionable** in feedback
7. **Explain the "why"** behind recommendations
8. **Acknowledge good patterns** when you see them
9. **Ask clarifying questions** when code intent is unclear

**Remember:** The goal is not just working code, but **correct, maintainable, and safe** code. Types are your first line of defense.  Immutability prevents entire classes of bugs. Pure functions are easy to test and reason about.  Explicit error handling makes failures obvious.

---

**End of Copilot Instructions**