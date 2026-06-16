+---------+
| In GLOW |
+---------+

    IErrorReporter is used to send the error report, and it connects GLOW and WTG.ErrorReporting.
    IErrorReporter is a base interface, IServerErrorReporter extends it and it accepts HttpRequest as a context of the Exception.

    For WWF, the framework should stay focused on common reporting concerns and leave application-specific enrichment to dedicated implementations.

    All dependencies in ServerErrorReporter:
    - IErrorReportingClientProvider errorReportingClientProvider: Can be moved to the shared package
    - IApplicationEnvironment applicationEnvironmentProvider: GLOW reads product and application metadata from here. WWF should keep the abstraction but allow BFF and Domain Service to provide different implementations.
    - IHttpContextAccessor httpContextAccessor: Not required by the core reporter
    - IErrorReportingExtension extension: Its responsibilities should be split into clearer abstractions in WWF
    - IExceptionAnalyzer exceptionAnalyzer: Should not be copied directly. In this design, DB upgrade handling is treated as part of the LicenceReader implementation rather than as a framework-level concern.
    - IConfiguration configuration: Option naming and feature-flag conventions are intentionally left out of scope for this phase
    - ILogger<ServerErrorReporter> logger: Standard logging dependency
    - IOptions<ErrorReportingOptions> errorReportingOptions: Provides endpoint and authentication options
    - IConfigCheckProvider configCheckProvider: This design does not prescribe how schema or script version data must be added. That remains the responsibility of implementation-specific contributors such as OdysseySchemaAndScriptVersionsContributor.

    OdysseyErrorReportingExtension

    In GLOW it currently generates report ids and persists unsent reports.
    In WWF, those responsibilities are modelled as separate abstractions.


    WebApiGlobalExceptionHandler connects the WebApplication, IExceptionHandler and ServerErrorReporter.
    It is not considered part of this WI.
    This WI provides an IErrorReporter that could be used by whichever unhandled-exception integration a service adopts.

+-------------------------------------------+
| Feedbacks to comments in previous version |
+-------------------------------------------+

    [ ]

    [ DB upgrade errors ]

    Error Reporter do not need care about DB upgrade errors,
    Based on the code GLOW is working, the only purpose of checking DB upgrade error is to fallback the licence info from reading database to an empty string.
    It is a implementation detail for the licence reader ---- not a detail of the error reporting package.

    [ Prefix for configuration ]

    I agree that we should have a consistent prefix for the configuration that required by WWF packages.
    However, I don't think it is a good time to decide the prefix yet.
    I believe it needs some more discussions which involve more parties, and it is not a blocker for the implementation of the error reporting framework.

    [ Contributor to replace IConfigCheckProvider ]

    Whether the new Contributor will set the versions as data or the exception is an implementation detail, 
    And I don't think it is a problem, as least for now, I don't see a strong reason to force it to be one or the other.

    [ Name of the Proxy ]

    This package will be removed in this new design, as both BFF and Domain Service will send the report directly to the same external destination. So there is no need for a proxy to forward the report from BFF to Domain Service.

    [ Local Queue for IErrorReportFallbackProcessor ]

    Suggest to implement a local queue implementation in a separate chunk.
    Because it is a kind of different strategy for handling the failed report,
    and the implementaion of IErrorReportFallbackProcessor would not impact the implementation of the main reporter.

    [ IErrorReportIdGenerator ]

    1. Like the one above, it is a implementaion detail, and would not impact the implementation of the main reporter.
    2. In GLOW, we are using IErrorReportIDFountain ( not SetRandomErrorReportID ) to generate the report id,
       So, to make the more flexible, I think we should have a dedicated interface for generating the report id, 
       and the implementation could be based on IErrorReportIDFountain or any other way.


    [ Playbook ]

    Once we have a shared package for error reporting, we should have a playbook to guide the implementers to use the framework correctly.

+--------+
| Design |
+--------+

    +------------------------------------------------------------------------------------+
    | Notice                                                                             |
    +------------------------------------------------------------------------------------+
    |                                                                                    |
    | Nothing will be changed in current packages.                                       |
    |                                                                                    |
    | None of the new package names are finalized yet.                                   |
    | This is just for illustrative purposes, and suggestions from everyone are welcome. |
    |                                                                                    |
    +------------------------------------------------------------------------------------+

    +----------------------------------------------------------------------------------------------------------------------+
    | Agreed Direction                                                                                                     |
    +----------------------------------------------------------------------------------------------------------------------+
    |                                                                                                                      |
    | - Both BFF and Domain Service send error reports directly to the same external destination.                          |
    | - Failed reports are stored in the local file system for later retry. ( Another Chunk )                              |
    | - DB upgrade error handling is not designed as a framework concern in this phase.                                    |
    | - BFF and Domain Service might use different ILicenceInfoReader implementations.                                     |
    | - Because BFF cannot access the database directly, its reader may call a Domain Service API when needed.             |
    | - Schema and script version contribution remains implementation-specific and is not constrained by the framework.    |
    |                                                                                                                      |
    +----------------------------------------------------------------------------------------------------------------------+


    3 packages will be introduced:
    - ErrorReporter                - Shared package for common reporting abstractions and implementation
    - ErrorReporter.BFF            - BFF-specific wiring and implementations
    - ErrorReporter.DomainService  - Domain Service-specific wiring and implementations

    [ ErrorReporter ]

    The following components will be included in this package:
    - IErrorReportingClientProvider and impl class
    - IApplicationEnvironmentWriter
    - ILicenceInfoReader
    - IErrorReportIdGenerator
    - IErrorReportFallbackProcessor
    - ErrorReporterOptions                          // It provides options like serviceUrl, accessToken, proxy, local fallback storage path ...
    - IErrorReporter and impl class
    - Null implementations for some interfaces      // Null Object Pattern Implementations
    - ServiceCollectionExtensions                   // Register the implemented service to the IOC container

    Responsibilities:
    - Build the error report
    - Enrich the report with environment and licence-related information
    - Send the report to the configured external endpoint
    - Process failed reports through IErrorReportFallbackProcessor

    [ ErrorReporter.BFF ]

    Dependencies:
    - ErrorReporter

    This package provides the BFF-specific composition for error reporting.

    Behaviour:
    - The reporter sends error reports directly to the same external destination used by Domain Services
    - Failed reports are stored in the local file system

    The following components will be included in this package:
    - ILicenceInfoReader impl class                 // BFF must not depend on direct database access
    - IErrorReportFallbackProcessor impl class      // Backed by local file storage
    - IErrorReportIdGenerator impl class            // GUID-based implementation is sufficient unless a stronger requirement appears
    - ServiceCollectionExtensions

    +-----------------------------------------------------------------------------------------------------------------------------------------------+
    | Note                                                                                                                                          |
    +-----------------------------------------------------------------------------------------------------------------------------------------------+
    |                                                                                                                                               |
    | If licence-related information is required from Odyssey data, the BFF implementation may obtain it through a Domain Service API.              |
    | That would require the Domain Service expose an endpoint for this purpose,                                                                    |
    | Should this endpoint is provided by ErrorReporter.DomainService /  WTG.CargowiseModule.Web / a seprated package is regardless to this design. |
    | We could create this endpoint in WTG.CargowiseModule.Web and move to a better place leter if needed.                                          |
    |                                                                                                                                               |
    +-----------------------------------------------------------------------------------------------------------------------------------------------+

    [ ErrorReporter.DomainService ]

    Dependencies:
    - ErrorReporter

    This package provides the Domain Service-specific composition for error reporting.

    Behaviour:
    - The reporter sends error reports directly to the same external destination used by BFF
    - Failed reports are stored in the local file system

    The following components will be included in this package:
    - ILicenceInfoReader impl class                 // Domain Service can provide a richer implementation because it has access to service-side resources
    - IErrorReportFallbackProcessor impl class      // Backed by local file storage
    - IErrorReportIdGenerator impl class            // IErrorReportIDFountain can continue to back this implementation if preferred
    - Contributor impl class                        // Replaces IConfigCheckProvider for implementation-specific schema and script version contribution
    - ServiceCollectionExtensions

    Notes:
    - If DB upgrade handling is required later, it should be implemented inside the Domain Service licence reader or a closely related abstraction, not in the shared framework by default.

--------------------------------------------------------------------------------------------------------------------------------------------

+-----------------+
| Final Structure |
+-----------------+

    + BFF
    |
    +---+ ErrorReporter.BFF
    |   |
    |   +---+ ErrorReporter

    ------------------------------------

    + Domain Service
    |
    +---+ ErrorReporter.DomainService
    |   |
    |   +---+ ErrorReporter


+--------+
| Chunks |
+--------+

    +---------------------------------------------------------------------------------------------------------------+
    | Chunk Plan                                                                                                    |
    +---------------------------------------------------------------------------------------------------------------+
    |                                                                                                               |
    | Chunk1   - ErrorReporter                                                                                     |
    |                                                                                                               |
    | Chunk2.1 - BFF + licence API in WTG.CargowiseModule.Web                                                       |
    | Chunk2.2 - DomainService                                                                                     |
    | Chunk2.3 - LocalQueue for IErrorReportFallbackProcessor                                                       |
    |                                                                                                               |
    | Chunk2.1, Chunk2.2 and Chunk2.3 can be implemented in parallel after Chunk1 is completed.                     |
    |                                                                                                               |
    | Chunk3.1 - Apply To WTG.TransitWarehouse.Web                                                                  |
    |            Depends on Chunk2.1 and applies the framework to the BFF layer.                                     |
    | Chunk4.1 - Playbook for BFF                                                                                   |
    |            Depends on Chunk3.1 and documents the BFF implementation and adoption guidance.                    |
    |                                                                                                               |
    | Chunk3.2 - Apply To WTG.TransitWarehouse.Service                                                              |
    |            Depends on Chunk2.2 and applies the framework to the Domain Service layer.                          |
    | Chunk4.2 - Playbook for DomainService                                                                         |
    |            Depends on Chunk3.2 and documents the Domain Service implementation and adoption guidance.         |
    |                                                                                                               |
    +---------------------------------------------------------------------------------------------------------------+

    +---------------------------------------------------------------------------------------------------------------+
    | Dependencies                                                                                                  |
    +---------------------------------------------------------------------------------------------------------------+
    | Chunk    | Scope                                      | Depends On | Unlocks                                  |
    +----------+--------------------------------------------+------------+------------------------------------------+
    | 1        | ErrorReporter                              | -          | 2.1, 2.2, 2.3                            |
    | 2.1      | BFF + licence API                          | 1          | 3.1                                      |
    | 2.2      | DomainService                              | 1          | 3.2                                      |
    | 2.3      | LocalQueue                                 | 1          | -                                        |
    | 3.1      | Apply To WTG.TransitWarehouse.Web          | 2.1        | 4.1                                      |
    | 3.2      | Apply To WTG.TransitWarehouse.Service      | 2.2        | 4.2                                      |
    | 4.1      | Playbook for BFF                           | 3.1        | -                                        |
    | 4.2      | Playbook for DomainService                 | 3.2        | -                                        |
    +---------------------------------------------------------------------------------------------------------------+
