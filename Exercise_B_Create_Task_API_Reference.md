# Exercise B: API Reference Entry

## Create a Task

`POST /api/v1/projects/{project_id}/tasks`

Creates a new task inside an existing project and assigns it to a project member. The new task starts with the status `open`.

### Request Headers

| Header | Value | Required | Description |
|---|---|---|---|
| `Authorization` | `Bearer <token>` | Yes | Access token for the authenticated user. |
| `Content-Type` | `application/json` | Yes | Format of the request body. |

### Path Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `project_id` | integer | Yes | The unique ID of the project that will contain the task. |

### Query Parameters

None.

### Body Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `title` | string | Yes | Short name for the task. 1 to 200 characters. |
| `description` | string | No | Longer details about the task. Up to 2,000 characters. Defaults to an empty string. |
| `assignee_id` | integer | Yes | The user ID of the person responsible for the task. This user must be a member of the project. |
| `due_date` | string | Yes | Due date in `YYYY-MM-DD` format (ISO 8601). Must not be in the past. |
| `priority` | string | Yes | Priority level. Allowed values: `low`, `medium`, `high`. |

### Example Request

```http
POST /api/v1/projects/15/tasks
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
Content-Type: application/json
```

```json
{
  "title": "Design login page mockup",
  "description": "Create a mobile-first mockup and share it with the team for review.",
  "assignee_id": 42,
  "due_date": "2026-12-15",
  "priority": "high"
}
```

### Response Codes

| Code | Meaning | When it occurs |
|---|---|---|
| `201 Created` | Success | The task was created. The response body contains the new task. |
| `400 Bad Request` | Malformed request | The request body is not valid JSON. |
| `401 Unauthorized` | Not authenticated | The `Authorization` header is missing, or the token is invalid or expired. |
| `403 Forbidden` | Not permitted | The token is valid, but the user does not have permission to create tasks in this project. |
| `404 Not Found` | Project not found | No project exists with the given `project_id`. |
| `422 Unprocessable Entity` | Validation failed | The JSON is valid, but a field is missing or invalid. Examples: an empty title, a past due date, a priority other than `low`, `medium`, or `high`, or an `assignee_id` that does not belong to a project member. |
| `429 Too Many Requests` | Rate limit exceeded | The user sent more than 100 requests per minute. Wait and retry. |
| `500 Internal Server Error` | Server error | An unexpected error occurred on the server. Retry later. If the problem continues, contact support. |

### Example Successful Response (201 Created)

The response includes a `Location` header containing the URL of the new task: `/api/v1/projects/15/tasks/308`.

```json
{
  "id": 308,
  "project_id": 15,
  "title": "Design login page mockup",
  "description": "Create a mobile-first mockup and share it with the team for review.",
  "assignee_id": 42,
  "due_date": "2026-12-15",
  "priority": "high",
  "status": "open",
  "created_by": 7,
  "created_at": "2026-11-27T09:30:00Z",
  "updated_at": "2026-11-27T09:30:00Z"
}
```

### Example Error Response (422)

```json
{
  "error": {
    "code": "validation_failed",
    "message": "One or more fields are invalid.",
    "details": [
      { "field": "priority", "issue": "Must be one of: low, medium, high." }
    ]
  }
}
```

---

## Design notes for peer critique

- All required fields are listed as required, and `description` is the only optional one, matching the brief.
- The response echoes every request field and adds server-generated ones (`id`, `status`, `created_by`, timestamps).
- `400` and `422` are kept separate so that a syntax error and a validation error are easy to tell apart.
