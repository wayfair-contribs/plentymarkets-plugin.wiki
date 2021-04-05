## Introduction

This document covers features that were identified but are not yet included in the solution.

## Test credentials

The user does not currently have a way to test the Wayfair credentials entered into the settings. This would prevent some service calls related to connectivity errors as the user would know the reason for failed connectivity between the plugin and Wayfair.

## Flush/Refresh OAuth token, re-try API calls

The user does not currently have a way to flush the stored OAuth token(s) used for Wayfair's APIs. In the event that Wayfair has to clear/invalidate the OAuth tokens on the Wayfair side, the plugin will lose connectivity until it determines the token to be invalid, but the plugin does not currently reattempt failed transactions after refreshing the token.

Additionally, if Wayfair tells the user that their OAuth tokens were deleted, there is currently no button for the user to press in order to instruct the plugin to discard its cached tokens and restore connectivity.