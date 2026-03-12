# DUAL Postman Collection

Complete Postman collection with 100 API requests organized across 14 folders. Includes environment variables and authentication setup for interactive API testing.

## Overview

This repository contains a ready-to-use Postman collection for the DUAL Platform API v3:

- **100 API Requests** - All endpoints fully documented
- **14 Organized Folders** - Grouped by API module
- **Environment Variables** - Pre-configured for your workspace
- **Bearer Token Auth** - JWT authentication built-in
- **Request Examples** - Sample bodies and parameters

## Quick Start

### 1. Import Collection and Environment

1. Open [Postman](https://www.postman.com/downloads/)
2. Click **File** → **Import**
3. Select `dual-api.postman_collection.json`
4. Click **File** → **Import** again
5. Select `dual-api.postman_environment.json`

### 2. Configure Environment Variables

1. Click the **Environment** dropdown (top right)
2. Select **dual-api**
3. Set the following variables:
   - `base_url`: `https://blockv-labs.io`
   - `access_token`: Your JWT token from login
   - `refresh_token`: Your refresh token
   - `api_key`: Your API key (optional)

### 3. Get an Access Token

1. Navigate to **Payments** → **Wallets** → **Login**
2. Click the **Body** tab
3. Set email and password
4. Click **Send**
5. Copy the `token` from the response
6. Paste it into the `access_token` environment variable

### 4. Start Testing

Click **Send** on any request to test it!

## API Folders (14 Modules)

| Folder | Requests | Purpose |
|--------|----------|---------|
| **Payments** | 2 | Payment configuration and deposits |
| **Support** | 4 | Support messages and feature requests |
| **Organizations** | 17 | Organization and member management |
| **Event Bus** | 8 | Actions and event execution |
| **Wallets** | 14 | Authentication and wallet management |
| **API Keys** | 3 | API key management |
| **Templates** | 7 | Template creation and management |
| **Objects** | 9 | Digital asset management |
| **Faces** | 6 | Face/variant management |
| **Storage** | 5 | File upload and management |
| **Notifications** | 7 | Messages and notifications |
| **Webhooks** | 6 | Webhook management |
| **Sequencer** | 4 | Batch and checkpoint management |
| **Indexer (Public)** | 7 | Public API (no auth required) |

## Environment Variables

Configure these in the `dual-api` environment:

| Variable | Default | Description |
|----------|---------|-------------|
| `base_url` | `https://blockv-labs.io` | API base URL |
| `access_token` | Empty | JWT bearer token |
| `refresh_token` | Empty | Token refresh value |
| `api_key` | Empty | API key for service auth |
| `organization_id` | Empty | Your organization ID |
| `wallet_id` | Empty | Your wallet ID |
| `template_id` | Empty | Template to test with |
| `object_id` | Empty | Object to test with |

## Authentication

### Bearer Token (JWT)

Most endpoints use bearer token authentication:

```
Authorization: Bearer {{access_token}}
```

The collection automatically includes this header on all requests.

### Getting a Token

1. Send a request to **Wallets** → **Login**
2. Use email and password credentials
3. Copy the `token` from the response
4. Update the `access_token` environment variable

### Refreshing Token

1. Send a request to **Wallets** → **Refresh Token**
2. Uses `{{refresh_token}}` from environment
3. Updates your `access_token`

### API Key Authentication

For service-to-service communication:

1. Send request to **API Keys** → **Create API Key**
2. Copy the generated key
3. Use in **X-API-Key** header

## Common Workflows

### Authentication Flow

1. **Login** - Get initial tokens
2. **Get Current Wallet** - Verify login success
3. **Refresh Token** - When token expires

### Working with Templates

1. **List Templates** - View all templates
2. **Get Template** - Get template details
3. **Create Template** - Create new template
4. **List Variations** - Get template variations
5. **Create Variation** - Add variation to template

### Working with Objects

1. **List Objects** - Get your objects
2. **Get Object** - Get object details
3. **Update Object** - Modify properties
4. **Search Objects** - Find by query
5. **Count Objects** - Get total count

### Organization Management

1. **List Organizations** - View your orgs
2. **Get Organization** - Get org details
3. **List Members** - See org members
4. **Add Member** - Invite user to org
5. **Create Role** - Define org role
6. **Update Member Role** - Change user role

### Setting Up Webhooks

1. **List Webhooks** - View existing webhooks
2. **Create Webhook** - Register new webhook
3. **Test Webhook** - Send test event
4. **Update Webhook** - Modify webhook
5. **Delete Webhook** - Remove webhook

## Request Examples

### Example: List Templates

```
GET {{base_url}}/templates
Authorization: Bearer {{access_token}}
Content-Type: application/json
```

Response:
```json
{
  "data": [
    {
      "id": "template_123",
      "name": "My Template",
      "description": "Template description"
    }
  ],
  "cursor": "next_page_cursor",
  "hasMore": true
}
```

### Example: Create Object

```
POST {{base_url}}/objects
Authorization: Bearer {{access_token}}
Content-Type: application/json

{
  "templateId": "template_123",
  "properties": {
    "name": "My Object",
    "status": "active"
  }
}
```

### Example: Execute Action

```
POST {{base_url}}/ebus/actions
Authorization: Bearer {{access_token}}
Content-Type: application/json

{
  "objectId": "obj_123",
  "actionType": "transfer",
  "target": "user_456"
}
```

## Using Pre-request Scripts

Postman pre-request scripts can automate common tasks:

### Auto-refresh Token

Set this in the Collection **Pre-request Script** tab:

```javascript
// Check if token needs refresh
if (pm.environment.get('token_expiry') < Date.now()) {
  // Automatically refresh
  pm.sendRequest({
    url: pm.environment.get('base_url') + '/wallets/token/refresh',
    method: 'POST',
    body: {
      mode: 'raw',
      raw: JSON.stringify({
        refreshToken: pm.environment.get('refresh_token')
      })
    }
  }, function (err, response) {
    pm.environment.set('access_token', response.json().token);
  });
}
```

## Using Tests

Add assertions to verify responses:

### Example Test Script

```javascript
pm.test("Status code is 200", function () {
  pm.response.to.have.status(200);
});

pm.test("Response has data field", function () {
  var jsonData = pm.response.json();
  pm.expect(jsonData).to.have.property('data');
});

pm.test("Save object ID", function () {
  var jsonData = pm.response.json();
  pm.environment.set('object_id', jsonData.data[0].id);
});
```

## API Reference

For detailed API documentation, visit:
https://dual-docs.vercel.app/docs/developer-kit/api-reference

## Tips & Tricks

### Save Variables from Response

In the request **Tests** tab:

```javascript
var jsonData = pm.response.json();
pm.environment.set('wallet_id', jsonData.id);
pm.environment.set('organization_id', jsonData.organizationId);
```

### Pagination

Use the cursor from the response:

```javascript
// After first request
var cursor = pm.response.json().cursor;
pm.environment.set('next_cursor', cursor);
```

Then use `cursor={{next_cursor}}` in the query string.

### Rate Limiting

Watch the response headers:

```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 42
X-RateLimit-Reset: 1234567890
```

Add delays between requests if needed.

### Batch Operations

Use Postman **Collection Runner** to run multiple requests:

1. Click **Runner** button
2. Select the collection
3. Click **Run**

## Troubleshooting

### 401 Unauthorized

- Verify `access_token` is set correctly
- Check token hasn't expired
- Use **Refresh Token** request to get new token

### 404 Not Found

- Verify `object_id`, `template_id`, etc. exist
- Check you're using correct resource IDs
- Ensure you have permission to access resource

### 422 Validation Error

- Check request body is valid JSON
- Verify required fields are present
- Review error message in response

### CORS Error

CORS is not applicable - Postman runs outside browser. If error appears, check:

- Correct API base URL
- Valid authentication
- Network connectivity

## Contributing

Have improvements? Submit a pull request:

1. Clone the repository
2. Update the Postman collection
3. Test all requests
4. Submit PR with changes

## Support

- Documentation: https://dual-docs.vercel.app
- GitHub Issues: https://github.com/ro-ro-b/dual-postman/issues
- Discord: https://discord.gg/dual

## Related Repositories

- [dual-sdk](https://github.com/ro-ro-b/dual-sdk) - TypeScript SDK
- [dual-cli](https://github.com/ro-ro-b/dual-cli) - Command-line interface
- [dual-openapi](https://github.com/ro-ro-b/dual-openapi) - OpenAPI specification
- [dual-migration-guide](https://github.com/ro-ro-b/dual-migration-guide) - v2 to v3 migration
- [dual-developer-kit](https://github.com/ro-ro-b/dual-developer-kit) - Complete developer kit

## License

MIT - Copyright (c) 2025 DUAL Platform
