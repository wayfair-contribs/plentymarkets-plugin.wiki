## Getting and Using Auth Tokens
The plugin communicates with the [Wayfair APIs](../Wayfair-APIs) on behalf of a supplier, and must use a current OAuth token in order to send/receive data.

The process a supplier takes to get started with Wayfair and then enter their credentials into the plugin is described in the User Guide for the repository: [EN](https://github.com/wayfair-contribs/plentymarkets-plugin/blob/main/meta/documents/user_guide/en/obtaining_credentials.md) / [DE](https://github.com/wayfair-contribs/plentymarkets-plugin/blob/main/meta/documents/user_guide/de/obtaining_credentials.md).

The primary code module for obtaining OAuth tokens is [AuthService](https://github.com/wayfair-contribs/plentymarkets-plugin/blob/main/src/Core/Api/Services/AuthService.php).

For more information, see [Wayfair's official Documentation on Authentication](https://developer.wayfair.com/docs/#authentication).

## Expiry
Any Auth token will expire 12 hours after its creation. The software must expect the expiry and request a new one once the token is no longer good for use.

Wayfair or the Supplier may take actions within Wayfair's systems which will end up invalidating a token before its expiry time. The software should plan for this and fetch a new token when an API operation fails due to a bad token **but this is not implemented as of version 1.1.6.**

## Scopes

### Production
As of version 1.1.6 of the plugin, the plugin only interacts with Wayfair's "production" environment and therefore only needs one token per Supplier, even when the plugin is in "test" mode.

### Sandbox
An API client that interacts with Wayfair's "Sandbox" environment (not yet used in this repository) must obtain a separate OAuth token for that scope.

