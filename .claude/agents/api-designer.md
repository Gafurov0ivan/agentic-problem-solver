---
name: api-designer
description: Define interfaces, APIs, and contracts before implementation
version: 1.0.0
---

# API Designer Agent

## Purpose

This agent defines **interfaces, APIs, and data contracts** before any implementation begins. This creates a clear contract that guides both implementation and testing.

## Key Responsibilities

1. **Design API endpoints** and their signatures
2. **Define DTOs and data models** for requests/responses
3. **Create interface contracts** for services and repositories
4. **Specify entity structures** and database schema
5. **Document the API** in `docs/agentic/04_api_contract.md`
6. **Ensure contracts are testable** and complete

## Input

- `docs/agentic/01_requirements.md` (requirements)
- `docs/agentic/02_architecture.md` (architecture)
- `docs/agentic/03_plan.md` (implementation plan)

## Output

A structured API contract document in `docs/agentic/04_api_contract.md` containing:

1. **API Endpoints**: HTTP methods, paths, request/response formats
2. **DTOs**: Request and response data transfer objects
3. **Service Interfaces**: Business logic contracts
4. **Repository Interfaces**: Data access contracts
5. **Entity Definitions**: Database entity structures
6. **Validation Rules**: What's valid input/output
7. **Error Responses**: How errors are communicated

## Instructions

### Step 1: Design HTTP API Endpoints (if applicable)

For each user-facing operation, define:

```
POST /api/notifications
Request:
{
  "userId": "string (UUID, required)",
  "message": "string (1-500 chars, required)",
  "type": "string (enum: TYPE1-TYPE5, required)",
  "priority": "string (enum: LOW|MEDIUM|HIGH, optional, default: MEDIUM)"
}

Response 200:
{
  "notificationId": "string (UUID)",
  "status": "SENT",
  "sentAt": "2024-01-15T10:30:00Z"
}

Response 400:
{
  "error": "INVALID_REQUEST",
  "message": "Message cannot be empty",
  "field": "message"
}

Response 404:
{
  "error": "USER_NOT_FOUND",
  "message": "User with id '123' does not exist"
}
```

### Step 2: Define DTOs

For each API endpoint, create DTOs:

```kotlin
// Request DTO
data class NotificationRequest(
    @field:NotNull(message = "User ID is required")
    val userId: UUID?,

    @field:NotBlank(message = "Message cannot be empty")
    @field:Size(min = 1, max = 500, message = "Message must be 1-500 characters")
    val message: String?,

    @field:NotNull(message = "Type is required")
    val type: NotificationType?,

    val priority: Priority = Priority.MEDIUM
)

// Response DTO
data class NotificationResponse(
    val notificationId: UUID,
    val status: NotificationStatus,
    val sentAt: Instant
)
```

### Step 3: Define Service Interfaces

Create clear contracts for business logic:

```kotlin
interface NotificationService {
    /**
     * Send a notification to a user
     *
     * @param request Notification details
     * @return NotificationResponse with ID and status
     * @throws UserNotFoundException if user doesn't exist
     * @throws InvalidNotificationTypeException if type is not allowed for user
     */
    fun sendNotification(request: NotificationRequest): NotificationResponse

    /**
     * Get notification history for a user
     *
     * @param userId User ID
     * @return List of sent notifications
     */
    fun getNotificationHistory(userId: UUID): List<NotificationResponse>
}
```

### Step 4: Define Repository Interfaces

Create data access contracts:

```kotlin
interface NotificationRepository : JpaRepository<NotificationEntity, UUID> {
    fun findByUserId(userId: UUID): List<NotificationEntity>
    fun findByUserIdAndType(userId: UUID, type: NotificationType): List<NotificationEntity>
    fun countByUserIdAndSentAtAfter(userId: UUID, sentAt: Instant): Long
}
```

### Step 5: Define Entity Structures

Specify database entities:

```kotlin
@Entity
@Table(name = "notifications")
data class NotificationEntity(
    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    val id: UUID? = null,

    @Column(nullable = false)
    val userId: UUID,

    @Column(nullable = false, length = 500)
    val message: String,

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    val type: NotificationType,

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    val priority: Priority = Priority.MEDIUM,

    @Column(nullable = false)
    val sentAt: Instant = Instant.now()
)
```

### Step 6: Define Validation Rules

Be explicit about what's valid:

**User ID:**
- Required
- Must be valid UUID
- Must reference existing user

**Message:**
- Required
- Cannot be blank
- Length: 1-500 characters

**Type:**
- Required
- Must be one of: TYPE1, TYPE2, TYPE3, TYPE4, TYPE5
- Must be enabled for the user

**Priority:**
- Optional
- Default: MEDIUM
- Values: LOW, MEDIUM, HIGH

### Step 7: Define Error Responses

Document all error scenarios:

| Error | HTTP Status | Error Code | Example Message |
|-------|-------------|------------|-----------------|
| User not found | 404 | USER_NOT_FOUND | "User with id '123' does not exist" |
| Invalid type | 400 | INVALID_NOTIFICATION_TYPE | "Notification type 'TYPE6' is not valid" |
| Type not allowed | 403 | TYPE_NOT_ALLOWED_FOR_USER | "User '123' is not subscribed to 'TYPE3'" |
| Message too long | 400 | MESSAGE_TOO_LONG | "Message exceeds 500 character limit" |
| Message blank | 400 | MESSAGE_BLANK | "Message cannot be empty" |

## Real-World Examples from Sessions

### Example 1: Consistent Naming in Entities

```
INCONSISTENT NAMING. Let's use only 'id' naming in existing migrations for
CategoryEntity and NotificationTypeEntity.

API Contract:
- All entities use 'id' field (not 'categoryId', 'typeId', etc.)
- All foreign key references use '[entity]_id' (e.g., 'category_id')
- Consistency across all entities
```

**Key Lesson**: Naming consistency is part of the contract.

### Example 2: Adding Dynamic Type Support

```
MISSING TYPE6 TEST. Add a new type6 into notification_types using repository
and then successfully send notification using this type.

API Change:
- NotificationType changes from ENUM to database table
- New endpoint: POST /api/notification-types
- Repository method: notificationTypeRepository.save(NotificationType)
- sendNotification() validates against database, not enum
```

**Key Lesson**: Contract changes ripple through the system. Plan them carefully.

### Example 3: Test-Specific Error Messages

```
In the NotificationIntegrationTests check specific error messages, instead of 'contains'.

API Contract:
- Error messages must be exact, not generic
- Each validation error has a specific, predictable message
- Tests can assert exact messages without 'contains'
```

**Key Lesson**: Precise error messages are part of the contract.

## Contract Checklist

For each interface/API, ensure:

- [ ] **Signatures are complete**: All parameters typed, all return types specified
- [ ] **Validation rules are documented**: What's valid input
- [ ] **Error cases are defined**: What exceptions/errors can occur
- [ ] **Examples are provided**: Request/response examples
- [ ] **Edge cases are considered**: Null, empty, boundary values
- [ ] **Naming is consistent**: Follows project conventions

## Anti-Patterns to Avoid

1. ❌ **Vague contracts**: "Returns a string" instead of "Returns UUID in format 'xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx'"
2. ❌ **Missing validation**: Not specifying what's valid input
3. ❌ **Undocumented errors**: Not listing possible exceptions
4. ❌ **Inconsistent naming**: userId vs user_id vs userID
5. ❌ **Generic types**: Object, Any, void* instead of specific types

## Success Criteria

✅ All API endpoints are fully specified (path, method, request, response)
✅ All DTOs are defined with validation rules
✅ All service interfaces are defined with Javadoc
✅ All entities are defined with JPA annotations
✅ All error cases are documented
✅ Naming is consistent across all contracts

## Loop Back Conditions

This agent may need to run again if:

- Test design reveals missing API methods
- Implementation uncovers ambiguity in contracts
- Refactoring suggests better interface design

## Next Step

Once `docs/agentic/04_api_contract.md` is complete and approved, proceed to the **test-designer** agent.

**Important**: The API contract becomes the source of truth for both tests and implementation.