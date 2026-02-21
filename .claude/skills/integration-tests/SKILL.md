---
name: integration-tests
description: Integration test guidelines and best practices
---

# Integration Test Guidelines

## Overview

Every module/service MUST have corresponding integration tests. When adding new functionality, integration tests MUST be created or updated.

## Test File Structure

### Naming Convention

- Test files: `{module-name}.integration.test.{ts,js,go}`
- Examples: `users.integration.test.ts`, `auth.integration.test.ts`

### Location

Organize tests near the code or in a dedicated test directory:

```
# Option A: Dedicated test directory
tests/
├── integration/
│   ├── users.integration.test.ts
│   ├── auth.integration.test.ts
│   └── helpers/
│       └── setup.ts

# Option B: Colocated with modules
src/
├── users/
│   ├── users.service.ts
│   └── users.integration.test.ts
```

## Running Tests

```bash
# Run all integration tests
npm run test:integration

# Run specific module tests
npm run test:integration -- --testPathPattern="users"
```

## Test Template

```typescript
describe('UserService Integration Tests', () => {
  let app: Application;
  let db: DatabaseClient;

  beforeAll(async () => {
    // Setup: start app, connect to test DB
    app = await createTestApp();
    db = app.get(DatabaseClient);
  });

  afterAll(async () => {
    // Cleanup: close connections
    await db.cleanup();
    await app.close();
  });

  describe('create', () => {
    it('should create a user with valid data', async () => {
      // Arrange
      const dto = { email: 'test@example.com', name: 'Test User' };

      // Act
      const result = await userService.create(dto);

      // Assert
      expect(result).toBeDefined();
      expect(result.email).toBe(dto.email);
    });

    it('should fail with invalid data', async () => {
      const dto = { email: 'invalid' };
      await expect(userService.create(dto)).rejects.toThrow();
    });
  });
});
```

## Mocking External Services

```typescript
const mockStorageService = {
  uploadFile: jest.fn().mockResolvedValue(undefined),
  getDownloadUrl: jest.fn().mockResolvedValue('https://mock-url.com/file'),
  deleteFile: jest.fn().mockResolvedValue(undefined),
};

const mockMessageQueue = {
  publish: jest.fn().mockResolvedValue(undefined),
  subscribe: jest.fn().mockResolvedValue(undefined),
};

// Use in test setup
providers: [
  UserService,
  { provide: StorageService, useValue: mockStorageService },
  { provide: MessageQueue, useValue: mockMessageQueue },
],
```

## Test Coverage Requirements

### For each service method, test:

1. **Happy path** — successful execution with valid input
2. **Validation errors** — invalid/missing required fields
3. **Not found errors** — non-existent resources
4. **Permission errors** — unauthorized access (if applicable)
5. **Edge cases** — empty lists, pagination boundaries

### CRUD Operations Checklist

| Operation | Tests Required |
|-----------|---------------|
| Create | Valid creation, validation errors, duplicate handling, permission check |
| Read (single) | Found, not found, permission check |
| Read (list) | Empty list, pagination, filtering, sorting |
| Update | Valid update, not found, validation errors, permission check |
| Delete | Valid deletion, not found, cascade handling, permission check |

## Database Considerations

### Test Isolation

- Each test should be independent
- Use `beforeEach` to clean up module-specific data
- Use unique identifiers: `test-user-${moduleName}-${Date.now()}`

### Cleanup Order

Clean up in reverse order of foreign key dependencies:
1. Child records first
2. Main records
3. Related entities
4. Test user last

### Test Database

- Use a separate database for integration tests
- Configure via environment variable: `DATABASE_URL_TEST`
- Reset state between test suites

## Checklist Before Committing

- [ ] All new service methods have integration tests
- [ ] Tests cover happy path and error cases
- [ ] Tests are isolated (don't depend on other tests)
- [ ] Cleanup properly removes all test data
- [ ] All tests pass: `npm run test:integration`
- [ ] No hardcoded IDs or timestamps that could cause flaky tests
