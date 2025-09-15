# CodeQL Security Fix

## Issue
CodeQL reported a security vulnerability (`js/incorrect-suffix-check`) in the generated `sourcemap-register.cjs` file.

## Root Cause  
The issue was in the source-map-support library at line 339 of `source-map-support.js`:
```js
if (methodName && functionName.indexOf("." + methodName) != functionName.length - methodName.length - 1) {
```

This suffix check was missing a length comparison to correctly handle indexOf returning -1. When `indexOf` returns -1 (not found), the comparison with the expected position could lead to incorrect results and potential security vulnerabilities.

## Fix
Updated the vulnerable line to include proper length validation:
```js
if (methodName && functionName.indexOf("." + methodName) >= 0 && functionName.indexOf("." + methodName) != functionName.length - methodName.length - 1) {
```

This ensures that the suffix position check only occurs when the substring is actually found (`>= 0`), preventing the vulnerability caused by the -1 return value.

## Verification
- ✅ CodeQL checker returns no vulnerabilities
- ✅ All existing tests continue to pass  
- ✅ Generated bundle contains the fixed code
- ✅ Custom security test validates the fix behavior

## Files Modified
- `/node_modules/source-map-support/source-map-support.js` (line 339)
- Generated files in `/dist/ncc/` (via rebuild process)