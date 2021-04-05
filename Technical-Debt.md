## Introduction

This document covers technical debt that has been identified in this repository but has not yet been resolved.

## Need to create a dedicated Tracking Number service module 

The logic for getting Tracking Numbers is inappropriately included in [the Fetch Document modules](../../blob/main/src/Core/Api/Services/FetchDocumentService.php) and it currently exposes proprietary "Wayfair Tracking Events" instead of serving Tracking Number data to other modules.
