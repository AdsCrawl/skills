# Connection-bound CDP file transfers

Read the current [file guide](https://docs.adscrawl.net/guides/cloud-browser-cdp-files) for full protocol details. The lifecycle Python helper does not implement WebSocket/file transport; use raw CDP plus HTTP or an SDK that supports these methods.

1. Start a saved profile, retain its profile ID and runtime session ID, and obtain a signed endpoint from `GET /cloud-browsers/{id}/sessions/{sessionId}/cdp-endpoint` with the API key. Keep the URL and its `cdpToken` private.
2. Connect that WebSocket. Send `{"id":1,"method":"AdsCrawl.getFileLease","params":{}}` on the root connection, without a page `sessionId`. Retain `connectionId` and `leaseId` (32 lowercase hexadecimal characters).
3. Upload raw bytes to `POST /cloud-browsers/{id}/sessions/{sessionId}/files`. Supply `x-api-key`, `X-Cloud-CDP-Token`, `X-Cloud-CDP-Connection`, `X-Cloud-CDP-Lease`, a percent-encoded `X-Cloud-File-Name`, `Content-Type: application/octet-stream`, and exact `Content-Length`. Use a UTF-8 basename of 1–240 bytes with no slash, control characters or edge spaces. Maximum upload: 32 MiB.
4. The response contains `fileId`, `name` and `size`. On a page session of that same connection, call `DOM.setFileInputFiles` with `files: [fileId]`, the input's `backendNodeId`, and current document `loaderId`. Use exactly one file ID. A local filesystem path is not accepted.
5. For downloads, call `Browser.setDownloadBehavior` on the root connection with `behavior: "allow"` and `eventsEnabled: true`. List `GET /cloud-browsers/{id}/sessions/{sessionId}/downloads` with the same headers. Poll until the chosen entry is `completed`, then GET `/downloads/{downloadId}/content`; maximum download: 128 MiB.
6. Keep the originating WebSocket open throughout. Its lease and uploads expire when it closes. On an expired connection, reconnect and request a new lease; do not reuse IDs. Do not automatically retry an uncertain upload (`CLOUD_CDP_UPLOAD_UNCONFIRMED`). Stop the cloud runtime and confirm `stopped` when the task is finished.

The API key authenticates the account; the CDP token and lease bind files to a specific live connection. Avoid logging any of them. Closing a file connection does not stop runtime billing.
