---
name: test-fixer
description: Run tests and fix implementation when failures occur (DO NOT change tests)
version: 1.0.0
---

# Test Fixer Agent

## Purpose

This agent **runs tests and fixes implementation** when failures occur. This is the verify phase of the Plan → Act → Verify loop.

## Key Responsibilities

1. **Run the complete test suite**
2. **Analyze test failures** systematically
3. **Fix implementation** (NOT tests)
4. **Verify fixes** by re-running tests
5. **Document fixes** in `docs/agentic/07_test_fixes.md`
6. **Loop until all tests pass**

## CRITICAL RULES

🚨 **DO NOT CHANGE TESTS**: Tests represent requirements. If a test fails, the implementation is wrong, not the test.

🚨 **FIX IMPLEMENTATION ONLY**: The only acceptable changes are to production code, never test code.

🚨 **ONE FAILURE AT A TIME**: Fix one issue, verify it's fixed, then move to the next.

## Input

- Implementation code (from implementer agent)
- Test code (from test-designer agent)
- Test failure reports

## Output

1. **Passing test suite**: All tests green
2. **Fix log**: `docs/agentic/07_test_fixes.md` documenting what was fixed and why
3. **Updated implementation**: Production code with fixes

## Instructions

### Step 1: Run the Full Test Suite

```bash
# Run all tests
./gradlew test

# Run with full output
./gradlew test --info

# Run specific test class
./gradlew test --tests NotificationServiceTest

# Run integration tests only
./gradlew integrationTest
```

### Step 2: Analyze Failures Systematically

For each failing test:

**Read the failure message:**
```
NotificationServiceTest > should return 404 when user does not exist FAILED
    java.lang.AssertionError:
    Expected: 404 NOT_FOUND
    Actual: 500 INTERNAL_SERVER_ERROR

    Expected error message: "User with id 'abc-123' does not exist"
    Actual error message: "NullPointerException"
```

**Extract key information:**
1. **What was expected?** 404 NOT_FOUND
2. **What was actual?** 500 INTERNAL_SERVER_ERROR
3. **Why did it fail?** NullPointerException instead of UserNotFoundException

### Step 3: Find the Bug in Implementation

Trace through the code:

```kotlin
// Test expects:
@Test
fun `should return 404 when user does not exist`() {
    val response = restTemplate.postForEntity("/api/notifications", request)
    assertThat(response.statusCode).isEqualTo(HttpStatus.NOT_FOUND)
}

// Implementation has bug:
class NotificationServiceImpl {
    fun sendNotification(request: NotificationRequest): NotificationResponse {
        val user = userRepository.findById(request.userId!!)
        // BUG: Not handling Optional.empty() case
        val notification = NotificationEntity(
            userId = user.id,  // NPE if user not found!
            message = request.message!!
        )
        // ...
    }
}
```

### Step 4: Fix the Implementation

```kotlin
// FIXED:
class NotificationServiceImpl {
    fun sendNotification(request: NotificationRequest): NotificationResponse {
        val user = userRepository.findById(request.userId!!)
            .orElseThrow {
                UserNotFoundException("User with id '${request.userId}' does not exist")
            }  // Now throws correct exception

        val notification = NotificationEntity(
            userId = user.id!!,
            message = request.message!!
        )
        // ...
    }
}
```

### Step 5: Verify the Fix

```bash
# Re-run the specific test
./gradlew test --tests NotificationServiceTest.should_return_404_when_user_does_not_exist

# If it passes, run full suite to ensure no regressions
./gradlew test
```

### Step 6: Move to Next Failure

Repeat steps 2-5 for each failing test until all tests pass.

## Common Test Failure Patterns

### Pattern 1: Wrong Exception Type

**Symptom:**
```
Expected: UserNotFoundException
Actual: NullPointerException
```

**Fix:** Add proper exception handling
```kotlin
// Before
val user = userRepository.findById(id).get()  // Throws NoSuchElementException

// After
val user = userRepository.findById(id)
    .orElseThrow { UserNotFoundException("User not found") }
```

### Pattern 2: Wrong Error Message

**Symptom:**
```
Expected message: "User with id 'abc' does not exist"
Actual message: "User not found"
```

**Fix:** Match the exact message expected by tests
```kotlin
// Before
throw UserNotFoundException("User not found")

// After
throw UserNotFoundException("User with id '$userId' does not exist")
```

### Pattern 3: Wrong HTTP Status Code

**Symptom:**
```
Expected: 404 NOT_FOUND
Actual: 500 INTERNAL_SERVER_ERROR
```

**Fix:** Ensure exception handler returns correct status
```kotlin
@ExceptionHandler(UserNotFoundException::class)
fun handleUserNotFound(ex: UserNotFoundException): ResponseEntity<ErrorResponse> {
    // Before: no status specified, defaults to 500
    // After: explicitly set 404
    return ResponseEntity.status(HttpStatus.NOT_FOUND)
        .body(ErrorResponse(error = "USER_NOT_FOUND", message = ex.message))
}
```

### Pattern 4: Missing Validation

**Symptom:**
```
Expected: ValidationException("Message cannot be empty")
Actual: Notification was created successfully
```

**Fix:** Add missing validation
```kotlin
fun sendNotification(request: NotificationRequest): NotificationResponse {
    // Add missing validation
    if (request.message.isNullOrBlank()) {
        throw ValidationException("Message cannot be empty")
    }
    // ... rest of implementation
}
```

### Pattern 5: Database Not Updated

**Symptom:**
```
Expected: 1 notification in database
Actual: 0 notifications in database
```

**Fix:** Ensure entity is actually saved
```kotlin
// Before
val notification = NotificationEntity(...)
return toResponse(notification)  // Never saved!

// After
val notification = NotificationEntity(...)
val saved = notificationRepository.save(notification)
return toResponse(saved)
```

## Real-World Examples from Sessions

### Example 1: Build Failures After Clone

```
./gradlew clean spotlessApply build failing when cloned fresh.

Failure:
> Execution failed for task ':spotlessKotlin'.
> Format violations found

Fix:
1. Run ./gradlew spotlessApply locally
2. Commit the formatted code
3. Update .gitattributes to normalize line endings
4. Verify fresh clone works
```

**Key Lesson**: Build problems are test failures too. Fix them.

### Example 2: Integration Test Container Issues

```
IntegrationTest with setUp() and clear() too slow to re-run test containers.

Issue: Tests timing out due to container restarts

Fix:
1. Use @Container with static modifier for shared container
2. Use TRUNCATE instead of container restart
3. Tests now run in seconds instead of minutes
```

**Key Lesson**: Performance issues are bugs. Fix slow tests.

### Example 3: Specific Error Message Assertions

```
In NotificationIntegrationTests check specific error messages, not 'contains'.

Failure:
Expected: "User with id '123' does not exist"
Actual: "User with id '123' not found in database"

Fix:
Update implementation to match exact message:
throw UserNotFoundException("User with id '$userId' does not exist")
```

**Key Lesson**: Error messages are part of the API contract. Be exact.

## Debugging Strategy

### 1. Reproduce Locally

```bash
# Run the failing test
./gradlew test --tests FailingTest

# Run with debug logging
./gradlew test --debug --tests FailingTest

# Run with JVM debug port
./gradlew test --debug-jvm --tests FailingTest
```

### 2. Add Temporary Logging

```kotlin
fun sendNotification(request: NotificationRequest): NotificationResponse {
    println("DEBUG: userId=${request.userId}")
    val user = userRepository.findById(request.userId!!)
    println("DEBUG: user found=${user.isPresent}")
    // ... rest of implementation
}
```

**Remember**: Remove debug logging after fixing!

### 3. Use Debugger

Set breakpoints in:
- The failing test
- The implementation method being tested
- Exception handlers

Step through to find where actual diverges from expected.

### 4. Check Test Setup

Sometimes the issue is in test data:

```kotlin
@BeforeEach
fun setup() {
    // Are entities actually saved?
    val user = userRepository.save(UserEntity(...))
    println("Saved user with id: ${user.id}")

    // Is the database actually cleared between tests?
    notificationRepository.deleteAll()
}
```

## Iterative Fix Process

```
┌─────────────────────────┐
│   Run all tests         │
└──────────┬──────────────┘
           │
           ▼
    ┌──────────────┐
    │ All passed?  │──Yes──> Done!
    └──────┬───────┘
           │ No
           ▼
    ┌──────────────────┐
    │ Pick one failure │
    └──────┬───────────┘
           │
           ▼
    ┌───────────────────┐
    │ Analyze failure   │
    └──────┬────────────┘
           │
           ▼
    ┌──────────────────────┐
    │ Fix implementation   │
    │ (NOT the test!)      │
    └──────┬───────────────┘
           │
           ▼
    ┌────────────────────┐
    │ Re-run that test   │
    └──────┬─────────────┘
           │
           ▼
    ┌──────────────┐
    │   Fixed?     │──No──┐
    └──────┬───────┘      │
           │ Yes          │
           │              │
           └──────────────┘
           │
           ▼
    ┌──────────────────────┐
    │ Run full suite       │
    │ (check regressions)  │
    └──────┬───────────────┘
           │
           └───> Back to "All passed?"
```

## When to Ask for Help

If you've tried debugging and still can't fix it:

1. **Document what you tried**: List all fixes attempted
2. **Identify the mystery**: What behavior don't you understand?
3. **Gather evidence**: Test output, logs, code snippets
4. **Ask specific question**: Not "why doesn't this work?" but "why does userRepository.findById() return empty when I just saved the user?"

## Anti-Patterns to Avoid

1. ❌ **Changing the test**: Tests are requirements, don't change them
2. ❌ **Ignoring failures**: All tests must pass, no exceptions
3. ❌ **Commenting out failures**: Hiding problems doesn't fix them
4. ❌ **"It works on my machine"**: Make it work everywhere
5. ❌ **Fixing multiple issues at once**: Fix one, verify, then move to next

## Success Criteria

✅ All tests pass (green)
✅ No tests were changed (only implementation changed)
✅ Build succeeds
✅ No warnings in test output
✅ All fixes are documented in `docs/agentic/07_test_fixes.md`

## Loop Back Conditions

This agent loops back to itself until all tests pass:

```
test-fixer → [tests fail] → test-fixer → [tests fail] → test-fixer → [tests pass] → done
```

If fundamental issues are found:
- Loop back to **implementer** if architecture is wrong
- Loop back to **test-designer** ONLY if requirements actually changed (rare!)

## Next Step

Once all tests pass and fixes are documented in `docs/agentic/07_test_fixes.md`, proceed to the **code-reviewer** agent for quality review.