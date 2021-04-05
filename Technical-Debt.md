## Introduction

This document covers technical debt that has been identified in this repository but has not yet been resolved.

## Create a dedicated Tracking Number service module 

The logic for getting Tracking Numbers is inappropriately included in [the Fetch Document modules](../../blob/main/src/Core/Api/Services/FetchDocumentService.php) and it currently exposes proprietary "Wayfair Tracking Events" instead of serving Tracking Number data to other modules. The comments in the code incorrectly describe the outputs of related functions.

This design is confusing to developers and muddles the contracts for modules in the repository. It is making high-level code dependent on low-level Wayfair implementations.

## Encrypt data placed in Plentymarkets storage

Due to the nature of the Plentymarkets storage APIs in use, the data that the plugin gets from Wayfair may be obtainable by other plugins running within the user's Plentymarkets app.
The caching of sensitive data should be reviewed in order to do it in a more secure way, such as the use of encryption.
