# Add Automatic Reconnection to Chrome

## Problem

When Chrome/Chromium restarts or crashes, the MCP server loses its connection and all subsequent tool calls fail with "Chrome not connected" errors. Users must manually restart the MCP server to restore functionality.

## Solution

This PR implements automatic reconnection logic that detects Chrome disconnection and attempts to reconnect automatically when any MCP tool is invoked.

## Changes

### Core Features

1. **Disconnect Detection** (`chrome-interface.ts`)
   - Added CDP disconnect event listener
   - Sets `client` to `null` when Chrome disconnects
   - Logs disconnect events for debugging

2. **Automatic Reconnection** (`chrome-interface.ts`)
   - New `ensureConnected()` private method with retry logic:
     - Maximum 5 reconnection attempts
     - 2-second delay between attempts
     - Prevents concurrent reconnection attempts
   - Called automatically at the start of all public async methods
   - Comprehensive logging for reconnection attempts

3. **ES Module Compatibility** (`chrome-interface.ts`, `server.ts`)
   - Fixed `__dirname` issue with `fileURLToPath(import.meta.url)`
   - Added `.js` extension to local imports (required for ES modules)

4. **Configuration Improvements**
   - Server port now configurable via `PORT` environment variable (default: 3001)
   - Added TypeScript as dev dependency for building
   - Updated `.gitignore` to exclude build artifacts

### Affected Methods

All public async methods now call `ensureConnected()`:
- `navigate()`
- `click()`, `doubleClick()`, `tripleClick()`
- `focusElementByIndex()`, `clickElementByIndex()`
- `type()`
- `getElementText()`
- `getPageInfo()`, `getPageState()`
- `goBack()`, `goForward()`
- `evaluate()`

## Testing

### Manual Testing

1. Start MCP server with Chrome running
2. Close Chrome completely
3. Relaunch Chrome
4. Call any MCP tool
5. Verify automatic reconnection occurs

### Expected Behavior

**Before:**
```
Error: Chrome not connected
```

**After:**
```
[Reconnect] Attempting to reconnect to Chrome...
[Reconnect] Successfully reconnected to Chrome
```

## Benefits

- **Improved Reliability**: Server survives Chrome restarts
- **Better UX**: No manual intervention required
- **Debugging**: Clear logs show connection state changes
- **Resilience**: Graceful handling of temporary disconnections

## Breaking Changes

None. This is a backward-compatible enhancement.

## Additional Notes

- The reconnection is lazy (on-demand) rather than proactive to avoid unnecessary polling
- The retry limit (5 attempts) and delay (2s) can be adjusted via private properties if needed
- The implementation is minimal to facilitate easy PR review and maintenance

## Test Results

### End-to-End Testing ✅

Tested with MCP SDK client (`@modelcontextprotocol/sdk`):

**Test Scenario:**
1. Start MCP server with Chrome running
2. Call `evaluate` tool - **Success** ✅
3. Kill Chrome process
4. Server logs: `[Connection] Chrome disconnected` ✅
5. Relaunch Chrome with CDP enabled
6. Call `evaluate` tool again
7. Server logs show:
   ```
   [Reconnect] Attempting to reconnect to Chrome...
   [Reconnect] Successfully reconnected to Chrome
   [Tool Used] evaluate
   ```
8. Tool call returns successfully ✅

**Conclusion:** Automatic reconnection works as expected with real MCP client.

## Checklist

- [x] Code compiles without errors
- [x] ES module compatibility verified
- [x] Disconnect detection tested
- [x] Reconnection logic implemented
- [x] All public methods protected
- [x] Logging added for debugging
- [x] End-to-end testing with real MCP client
