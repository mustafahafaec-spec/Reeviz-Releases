# Reeviz v0.5.3

Reeviz is an Autodesk Revit add-in for model coordination, link management, Navisworks export, road and landscape modeling, BIM quality auditing, parameter management and COBie data extraction.

## Compatibility

- Autodesk Revit 2021–2026 on Windows x64.
- Revit 2021–2024: .NET Framework 4.8; Revit 2025: .NET 8; Revit 2026: modern Windows runtime target (default .NET 10).
- Dedicated Revit 2025.5 compatibility is not claimed.
- Portal: compatible Neevis version **v1.11.5**.

## Reeviz tools

| Tool | Purpose |
| --- | --- |
| Portal | Connect Revit and Navisworks, transfer temporary coordination geometry or permanent Direct Shapes, Masses and native Floors. Point Cloud and native Ducts, Pipes and Conduits are BETA. |
| ProLink | Add, organize, reload and replace RVT links from local files, Autodesk cloud sources and Desktop Connector; manage placement, worksets and link metadata. |
| NWCGo | Prepare 3D views and export NWC files across multiple models or from the open model, including a separate NWC per linked model; manage export profiles and scheduled tasks. |
| Landscaper (BETA) | Import a road surface from an NWC file, model curbs along its edges, align paving floors to curbs, flatten floors such as road markings onto the surface, and draw one unbroken pattern over several floors. |
| Auditor (BETA) | Audit model quality, parameters and families using configurable weighted criteria and exportable findings; includes Design Options and Phases checks. Model Size Intelligence is coming soon. |
| ParaKit | Manage shared, project and family parameters, category bindings, and Excel/TXT import/export workflows. |
| ParaFill (BETA) | Fill existing parameters using reusable selection pools, profiles, Excel and supported equation/room/key workflows. |
| COBie Extractor (BETA) | Configure COBie setups, map parameters and create or append structured Excel workbooks. |

Beta features are available for wider testing. Review results on appropriate project copies before relying on them for production deliverables.

New Profile (+) creates a separate named configuration without overwriting an existing profile. Auditor starts with default criteria; COBie creates a new setup; ParaFill, ParaKit and NWCGo save the current configuration/import rows into a new profile.

Saved profiles load automatically when selected; reopening a profile-based tool restores its latest saved selection (where applicable) or its normal default configuration. External profile import remains a separate action.

COBie Extractor requires a valid Document Owner email before saving a setup or exporting. Contact uses Key Parameter or manual filling (None); the Email field remains parametric regardless of its imported Reference color.

## Installation

Obtain the Reeviz v0.5.3 installer from the [official release repository](https://github.com/mustafahafaec-spec/Reeviz-Releases) when available. Choose the supported Revit versions installed on your computer. Reeviz uses per-host, side-by-side installation; restart Revit to load a newly installed version. For manual deployment, use the matching Revit-year package only.

## About Reeviz

Review the installed version, license and activation status, appearance preferences, update options, reporting and contributor credits.

## Licensing and Usage Data

Public Reeviz builds support **internet activation** and **manual activation** using the Machine Code shown in the Reeviz activation window. Reeviz also provides the established 7-day free trial and local deactivation workflow.

Licensed operation includes background authorization checks. A previously verified authorization may allow limited temporary offline use when the licensing service is unavailable. If the installed build becomes incompatible with current licensing requirements, Reeviz may require a compatible public update before licensed tools can continue; the existing Reeviz updater is used for that process.

Reeviz maintains aggregate product-usage statistics for product improvement and processes them automatically in the background. Data categories, retention and network behavior are described at a higher level in the installer **Terms, Licensing, Network Checks and Privacy Notice**. The About Reeviz UI does not provide a manual usage-statistics export control.

## Release notes

See [Reeviz v0.5.3 release notes](Release%20Notes/RELEASE_NOTES_v0.5.3.md) for changes and known issues.

Copyright © 2026 Mustafa Hesham. All rights reserved.

Copyright © 2026 Aya Saeed. All rights reserved.

