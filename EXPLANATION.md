# Bug Explanation

### What was the bug?
The `HttpClient` failed to attach an Authorization header when oauth2Token was a plain object (e.g., { accessToken: '...' }). The request was sent without any authentication credentials.

### Why did it happen?
The code used an explicit `instanceof OAuth2Token` check to determine if the token was valid. 
```typescript
if (
  !this.oauth2Token ||
  (this.oauth2Token instanceof OAuth2Token && this.oauth2Token.expired)
)
```
If `this.oauth2Token` was a plain object (truthy but not an instance of `OAuth2Token`), the condition evaluated to `false` (i.e., "token is valid"), skipping the refresh logic. However, subsequent code relied on `this.oauth2Token` being an instance (to call methods like `.asHeader()`), leading to failures or incorrect behavior.

### Why does your fix solve it?
The fix modifies the condition to explicitly treat any token that is *not* an instance of `OAuth2Token` as invalid, forcing a refresh:
```typescript
if (
  !this.oauth2Token ||
  !(this.oauth2Token instanceof OAuth2Token) || // Added check
  this.oauth2Token.expired
)
```
This ensures that whether the token is missing, expired, or malformed (plain object), a fresh, valid `OAuth2Token` instance is generated.

### ONE realistic case / edge case your tests still don’t cover
Server-Client Clock Skew.

`const now = Math.floor(Date.now() / 1000);` (Line 11): Gets the client's local time.

`return now >= this.expiresAt;` (Line 12): Compares it to the server-provided expiry.

If the client’s clock is 2 minutes slow, the code thinks a token is valid, but the server will reject it with a 401, causing the request to fail despite the "fix."
