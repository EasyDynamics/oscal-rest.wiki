# DRAFT ‐ For Public Review and Feedback

The proposed OSCAL REST OpenAPI specification is defined using the OpenAPI 3.0 standard. It addresses both OSCAL XML, OSCAL JSON and OSCAL YAML content for all seven OSCAL models and provides for identity assertion.

Each OSCAL model has a primary set of REST API endpoints for the OSCAL content itself, as well as endpoints for snapshots and attachments. OSCAL profiles have an additional set of endpoints related to resolved profiles and snapshots of resolved profiles.

| The proposed OSCAL REST API specification is expressed using the OpenAPI 3.0 standard here:<br />[https://raw.githubusercontent.com/EasyDynamics/oscal-rest/RefactorRestAPI/basicRestapi.yaml](https://raw.githubusercontent.com/EasyDynamics/oscal-rest/RefactorRestAPI/basicRestapi.yaml)<br /><br />The spec may be more easily viewed using Swagger:<br />[https://app.swaggerhub.com/apis-docs/brian-easyd/oscal-rest](https://app.swaggerhub.com/apis-docs/brian-easyd/oscal-rest) |
| --- |

## Please Provide Feedback
This is a DRAFT specification. Feedback is welcome and encouraged!

The best way to express feedback or request changes about this DRAFT specification is by opening a new [GitHub issue](https://github.com/EasyDynamics/oscal-rest/issues) or by commenting on an existing issue if one already exists on the topic.


# SPECIFICATION FORMAT 


## Client Requests OSCAL Files From Server
The OSCAL specification allows OSCAL content to exist as XML, JSON, or YAML. While the OSCAL REST OpenAPI specification uses JSON for most interactions, the following method/endpoint combinations must honor the `Accept` HTTP header for JSON, XML, and YAML:
- `GET /[model-name]/{Identifier}`
- `GET /[model-name]/{Identifier}/snapshot/{Identifier}`
- `GET /profile/{Identifier}/resolved-catalog`
- `GET /profile/{Identifier}/resolved-snapshot/{Identifier}`

When `Accept` is set to:
- `application/json` or `application/oscal+json` return the OSCAL content in JSON format;
- `application/xml` (preferred by RFC 7303) or `text/xml` (deprecated by RFC 7303) or `application/oscal+xml` return the OSCAL content in XML format; or
- `application/yaml` or `text/yaml` return the OSCAL content in YAML format.

When returning the OSCAL content, the implementation _must_ set the `Content-type` header to:
- `application/json` when returning the OSCAL content in JSON format;
- `application/xml` when returning the OSCAL content in XML format; or
- `application/yaml` when return the OSCAL content in YAML format.

### Client Sends OSCAL Files To Server

Similarly, XML, JSON or YAML OSCAL files may be used with the following method/endpoint combinations:
- `POST /[model-name]`
- `PUT /[model-name]/{Identifier}`

In these cases, the client must include the `Content-type` HTML header and set it to one of the following:
- `application/json` when sending an OSCAL file in JSON format;
- `application/xml` when sending an OSCAL file in XML format; or
- `application/yaml` when sending an OSCAL file in YAML format.

The implementation _must_ accept all three OSCAL formats. OSCAL content sent to the server in any one of the three formats _must_ be made available in all three formats for the relevant GET method/endpoint combinations.

## Conventions and Organization

In the content below, all endpoint syntax is provided as:

| `METHOD /[model-name]`<br />`METHOD /[model-name]/{identifier}`<br />`METHOD /[model-name]/{identifier}/snapshot`<br />`METHOD /[model-name]/{identifier}/snapshot/{identifier}`<br />`METHOD /[model-name]/{identifier}/attachment`<br />`METHOD /[model-name]/{identifier}/attachment/{identifier}` |
|:--- |

The `[model-name]` is always one of the seven root-level OSCAL model names exactly as they are defined in the OSCAL syntax. Simply replace `[model-name]` with any one of the following:

- `catalog`
- `profile`
- `component-definition`
- `system-security-plan`
- `assessment plan`
- `assessment-results`
- `plan-of-action-and-milestones`

Further, the REST API specification requires implementation-assigned unique identifiers, indicated in the endpoint syntax with `{identifier}`. The implementation should generate UUID v4 or v5 values and assign them to OSCAL files and snapshots. Please note, as with the OSCAL specification itself, the alphabetic characters `a – f` representing hexadecimal values 10 – 15 within a UUID value should always be expressed as lower-case.

The remaining sections of this document are organized as follows:

- **Primary Endpoints** – endpoints that interact with the working copy of the OSCAL files themselves.
- **Snapshot Endpoints** – endpoints that allow the creation and management of snapshots for a given OSCAL file, providing for version history.
- **Attachment Endpoints** – endpoints that allow any file type to be attached to an OSCAL file.
- **Profile Resolution Endpoints** – endpoints that perform live profile resolution and the management of snapshot-in-time profile resolution.

## Primary Endpoints

The following methods apply to every defined OSCAL model.

| **Method** | **Description** |
| --- | --- |
| `GET /[model-name]` | Lists all items of that model type for which the user has access, including each item's ID and Title. |
| `POST /[model-name]` | Adds a new item of that model type. |
| `GET /[model-name]/{identifier}` | Gets a specific item of that model type by its identifier. |
| `PUT /[model-name]/{identifier}` | Replaces a specific item of that model type by its identifier. |
| `PATCH /[model-name]/{identifier}` | Adds to or replaces part of a specific item of that model type by its identifier. |
| `DELETE /[model-name]/{identifier}` | Removes a specific item of that model type by its identifier. |

**NOTES**:

- The implementation assigns and returns an identifier following a `POST` method.
- The first `GET` method returns a list of accessible content with the implementation-assigned identifiers.
- OSCAL-compliant UUIDs are highly encouraged, but not required.
  - NOTE: OSCAL requires only lower-case characters for hex values `a` through `f` in UUID values.
- OSCAL import statements should reference other files within the repository using the REST `GET` method.
  - Example: A profile's import catalog statement would reference a catalog within the repository using:<br />
 `"href" : "https://api.example.com/catalog/a81f0611-3404-40d9-9d97-fcb067989af8"`
  - If the catalog is public/read-only or the user has access, this would resolve by any OSCAL tool that can reach `api.example.com`.
---
## Snapshot Endpoints

The following methods are available for making and managing point-in-time snapshots of an OSCAL file.

| **Method** | **Description** |
| --- | --- |
| `GET /[model-name]/{identifier}/snapshot` | Lists all snapshots of the identified item, including snapshot ID and date created. |
| `POST /[model-name]/{identifier}/snapshot` | Creates a new snapshot of the identified item. |
| `GET /[model-name]/{identifier}/snapshot/{identifier}` | Gets a specific snapshot. |
| `PATCH /[model-name]/{identifier}/snapshot/{identifier}` | Adds to or replaces part of the specified snapshot |
| `DELETE /[model-name]/{identifier}/snapshot/{identifier}` | Removes the identified snapshot. |

**NOTES**:

- No `PUT`: Due to the nature of snapshots, there is no `PUT`, as we would never replace a snapshot.
- Limited Patching: We only allow patching for purposes of adding properties to the metadata or updating an import statement to point to a snapshot of the upstream item. We are considering whether the specification should formally limit a snapshot PATCH to only those functions.
---
## Attachment Endpoints

The following methods are available for managing attachments associated with an OSCAL file.

| **Method** | **Description** |
| --- | --- |
| `GET /[model-name]/{identifier}/attachment` | Lists all the attachments of the identified OSCAL file stored within the repository. |
| `POST /[model-name]/{identifier}/attachment` | Adds a new attachment to the repository, scoped to the identified OSCAL file and assigns an attachment ID to it. |
| `GET /[model-name]/{identifier}/attachment/{identifier}` | Gets a specific attachment. |
| `PUT /[model-name]/{identifier}/attachment/{identifier}` | Replaces a specific attachment with the file provided. |
| `DELETE /[model-name]/{identifier}/attachment/{identifier}` | Removes a specific attachment. |

**NOTES**:

- An OSCAL file within the repository would use the second GET endpoint for references to any attachment.
- When `POST`ing an attachment, the OSCAL file should be updated (`PATCH`ed with the appropriate link to the attachment.)
- For `DELETE`, some implementation details still need to be decided, such as whether the implementation should enforce referential integrity by blocking the delete if the OSCAL file (or any of its snapshots) still references the attachment.
- There is no `PATCH` for attachments as they are often binary, thus a patch would be invalid. Attachments should always be replaced, not updated.

**EXAMPLE**:

An SSP's authorization boundary diagram exists as a PDF attachment. (`boundary.pdf`)

- The calling client uploads the `boundary.pdf` diagram into the repository using:<br />
`POST /system-security-plan/{ssp-uuid-value}/attachment`
- The implementation assigns an attachment identifier and returns that identifier to the calling client. ( `attachment-uuid-value` )
- The calling client then sets or updates the reference to the attachment in the SSP by patching:
`//system-characteristics/authorization-boundary/diagram/link/@href`
with the value:
`https://api.example.com/system-security-plan/{ssp-uuid-value}/attachment/{attachment-uuid-value}`
---
## Profile Resolution Endpoints

For OSCAL profiles, there are also resolved profile methods.

One method resolves a profile on demand and returns the resulting resolved profile catalog. The remaining methods allow for capturing and managing a snapshot in time of a resolved profile catalog. Profile snapshots are designed to capture the resolution at a point in time, such as to demonstrate the control definitions in effect at the time of an assessment.

Today, the result of profile resolution is very static. As OSCAL reaches its full potential there will be differences in resolution results depending on _when_ a profile is resolved. This is due to more complex layering of profiles and more dynamic updates to overlay profiles and referenced catalogs.

The following profile resolution methods are available.

| **Method** | **Description** |
| --- | --- |
| `GET /profile/{identifier}/resolved` | Returns a resolved profile catalog based on current content. |
| `POST /profile/{identifier}/resolved-snapshot` | Caches a resolved profile catalog at a point in time. |
| `GET /profile/{identifier}/resolved-snapshot` | Retrieves the list of cached resolved profile catalogs, including their ID and resolution timestamp. |
| `GET /profile/{identifier}/resolved-snapshot{identifier}` | Retrieves a specific resolved profile catalog snapshot. |
| `DELETE /profile/{identifier}/resolved-snapshot{identifier}` | Removes a specific resolved profile catalog snapshot. |

NOTES:

- **Usage Example**: At the time of an assessment, snapshots can be taken of both the SSP and the resolved profile catalog. The SSP snapshot can then be patched to import the resolved profile snapshot as a means of preserving the state of control definitions at the time of assessment.
---
# SUPPORTING INFORMATION

## Specification Versioning  

The OSCAL REST OPEN API Specification uses [Semantic Versioning 2.0](https://semver.org/), which is summarized on the web site as follows:
```
Given a version number MAJOR.MINOR.PATCH, increment the:

MAJOR version when you make incompatible API changes
MINOR version when you add functionality in a backward compatible manner
PATCH version when you make backward compatible bug fixes
Additional labels for pre-release and build metadata are available as extensions to the MAJOR.MINOR.PATCH format.
```

### Identifying Specification Version in Syntax
Methods for identifying the specification version number as part of the REST API syntax are being considered as part of [this issue](https://github.com/EasyDynamics/oscal-rest/issues/79). Please review the issue and provide feedback on this important topic area.

Consistent with REST API best practices, candidate options include:
- URI Versioning: Including the version as part of the endpoint definition, such as `GET {base-url}/1.0.0/catalog/{identifier}`
- Header Versioning: Including the version in the HTTP headers.
- Body Versioning: Included in the request itself. 

## BASE Uniform Resource Locator (URL)

Consistent with REST API principles, the endpoints defined in the specification appended to the end of a **base URL**, which is defined by the implementation. A base URL may include just a host name, or a combination of host name and path. 

The following are examples of valid base URLs:
- `https://api.example.gov` (Example: The complete syntax to fetch a list of catalogs would be `GET https://api.example.gov/catalog`)
- `https://www.example.gov/api` (Example: The complete syntax to fetch a list of catalogs would be `GET https://www.example.gov/api/catalog`)

Note that if URI Versioning is selected, the examples above would instead be `GET https://api.example.gov/1.0.0/catalog` and `GET https://www.example.gov/api/1.0.0/catalog` respectively. 


---
# SECURITY CONSIDERATIONS

## TLS 1.3 or Higher

Any server implementation of the API specification should enforce TLS 1.3 or higher for communication with API clients to ensure confidentiality of sensitive security information, as well as to ensure the integrity of all information exchanged. As of January 1, 2024, [NIST SP 800-52r2](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-52r2.pdf) requires TLS 1.3 for U.S. Federal government systems.

TLS should be implemented using FIPS 140-2 or 140-3 validated cryptographic modules. This is required for U.S. Federal government systems. 

## Access Control

The implementation must enforce access control based on an asserted identity or access token as described in the [_OpenAPI Guide's Authentication and Authorization_](https://swagger.io/docs/specification/authentication/) section, and only responds with content to which the asserted identity has access.

For example, if a user only has access to two out of six SSPs within the implementation, the `GET /system-security-plan` endpoint will only return the two SSP to which the user is granted access. The other SSPs are not included in the list. If the user attempts to directly `GET` an SSP for which they do not have access, the implementation would return either `401 Unauthorized` or `404 Not Found` , but would not return the unauthorized content.

NOTE: The decision as to whether this use case would return `401` or `404` is implementation specific. While `401` is the correct response, a common security practice is to return a `404` error so that a malicious user cannot know the difference between content that doesn't exist and content for which the user is not authorized.