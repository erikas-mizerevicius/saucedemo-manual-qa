# BUG-001 – Login Error Message Overflows Its Container

**Severity:** Minor

**Priority:** Medium

**Category:** UI / Visual

**Affected Test Cases:** SD-002, SD-003

**Environment:** SauceDemo, Opera GX, Windows 11

## Preconditions

- The SauceDemo login page is open.

## Steps to Reproduce

1. Enter `standard_user` as the username.
2. Enter an incorrect password.
3. Click Login.
4. Observe the error message container.
5. Repeat the test using an incorrect username.

## Expected Result

The error message should fit properly inside its container without overflowing the red border.

## Actual Result

The error message text extends beyond the red border of the error message container.

## Status

Open

## Additional Notes

The authentication error is displayed correctly and login is prevented. The observed issue is limited to the visual layout of the error message.
