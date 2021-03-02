The plugin communicates with the Wayfair APIs on behalf of a supplier, and must use a current OAuth token in order to send/receive data.
The process is described in the User Guide for the repository: [EN](https://github.com/wayfair-contribs/plentymarkets-plugin/blob/main/meta/documents/user_guide/en/obtaining_credentials.md) / [DE](https://github.com/wayfair-contribs/plentymarkets-plugin/blob/main/meta/documents/user_guide/de/obtaining_credentials.md).

The primary code module for obtaining OAuth tokens is [AuthService](https://github.com/wayfair-contribs/plentymarkets-plugin/blob/main/src/Core/Api/Services/AuthService.php).

For more information, see [Wayfair's official Documentation on Authentication](https://developer.wayfair.com/docs/#authentication).