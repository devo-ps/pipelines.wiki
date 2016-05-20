## GET `/api/pipelines`

Returns:

```
{
  pipelines: [
    {
        id: (string),
        name: (string)
        description: (string)
    }
  ]
}
```

## POST `/api/pipelines/1/run`

Body: `{ params: {..} }` (no need for params at first)

Returns:

```
{
  task_id: (string)
}
```

## GET /api/pipelines/1/status/{task-id} (returns status)

UI can poll this endpoint. We can improve this into websocket later

Returns:

```
status: (string) ("success", "error", "pending")
```

## GET `/api/pipelines/1/log/{task-id}` (returns logs and status)

UI can poll this endpoint. We can improve this into websocket later

Returns:

```
log: (string) (this can be very multiline long)
```