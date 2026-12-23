# Changelog

All notable changes to the `gunspec` Python package. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the package follows [Semantic Versioning](https://semver.org/).

## 0.14.0 (2026-12-23)


### Added

* action types for hand-cranked, volley and rotating-drum guns (ca11e0d)
* blank-firing category, plus catalogue#66 pointer (contradictions, empty figures) (ff482c1)
* catalogue change feed with field diffs, /v1/changes, RSS and webhook changes (1bdf04f)
* confidence and completeness reported apart on /v1/data/confidence (f90da77)
* discovery dedupe, catalogue change feed (/v1/changes, What's new, portal and staff pages) (e6b6051)
* mixed materials name each piece with its own material (f6b6088)
* name a scanned book by its title in a record's sources (5287617)
* passkeys for customers and staff, More from Buun Group, standards 2.13.0 [skip ci] (620b1c8)
* rights on media and PNG copies of SVG assets (4256084)
* weight with an empty magazine, and a labelled empty-weight estimate (c79e7a0)


### Fixed

* cookie banner close, Python SDK docstring, and PR #30 (data-quality review) (73a5416)
* **sdk-python:** list_changes docstring fits the 110-column limit (5a142d7)
* **sdk:** python types mirror the spec, and the TypeScript SDK goes to 0.18.0 (67d69c3)
* **sdk:** python types mirror the spec, and the TypeScript SDK goes to 0.18.0 (c6af034)

## 0.13.0 (2026-12-23)


### Added

* action types for hand-cranked, volley and rotating-drum guns (ca11e0d)
* blank-firing category, plus catalogue#66 pointer (contradictions, empty figures) (ff482c1)
* catalogue change feed with field diffs, /v1/changes, RSS and webhook changes (1bdf04f)
* confidence and completeness reported apart on /v1/data/confidence (f90da77)
* discovery dedupe, catalogue change feed (/v1/changes, What's new, portal and staff pages) (e6b6051)
* mixed materials name each piece with its own material (f6b6088)
* name a scanned book by its title in a record's sources (5287617)
* passkeys for customers and staff, More from Buun Group, standards 2.13.0 [skip ci] (620b1c8)
* rights on media and PNG copies of SVG assets (4256084)
* weight with an empty magazine, and a labelled empty-weight estimate (c79e7a0)


### Fixed

* cookie banner close, Python SDK docstring, and PR #30 (data-quality review) (73a5416)
* **sdk-python:** list_changes docstring fits the 110-column limit (5a142d7)
* **sdk:** python types mirror the spec, and the TypeScript SDK goes to 0.18.0 (67d69c3)
* **sdk:** python types mirror the spec, and the TypeScript SDK goes to 0.18.0 (c6af034)

## 0.12.0 (2026-12-23)


### Added

* name a scanned book by its title in a record's sources (5287617)

## 0.11.0 (2026-12-20)


### Added

* action types for hand-cranked, volley and rotating-drum guns (ca11e0d)
* blank-firing category, plus catalogue#66 pointer (contradictions, empty figures) (ff482c1)
* confidence and completeness reported apart on /v1/data/confidence (f90da77)
* mixed materials name each piece with its own material (f6b6088)
* passkeys for customers and staff, More from Buun Group, standards 2.13.0 [skip ci] (620b1c8)
* rights on media and PNG copies of SVG assets (4256084)
* weight with an empty magazine, and a labelled empty-weight estimate (c79e7a0)


### Fixed

* cookie banner close, Python SDK docstring, and PR #30 (data-quality review) (73a5416)
* **sdk-python:** list_changes docstring fits the 110-column limit (5a142d7)
* **sdk:** python types mirror the spec, and the TypeScript SDK goes to 0.18.0 (67d69c3)
* **sdk:** python types mirror the spec, and the TypeScript SDK goes to 0.18.0 (c6af034)

## 0.10.0 (2026-10-22)


### Added

* catalogue change feed with field diffs, /v1/changes, RSS and webhook changes (1bdf04f)
* discovery dedupe, catalogue change feed (/v1/changes, What's new, portal and staff pages) (e6b6051)

## 0.9.0 (2026-10-09)


### Added

* a release ledger and GET /v1/releases for new firearm models (71b1120)

## 0.8.1 (2026-10-04)


### Fixed

* responses stop carrying console columns, and the spec says which fields are conditional (9452b45)
* **sdk-python:** sort the package imports and wrap two long comments so the PyPI lint passes (bd2d39a)

## 0.8.0 (2026-10-04)


### Added

* abuse holds, monthly limits, edge blocking, Google reports and the staff pages for them (680c46f)
* endpoint credits, staff leaderboard, and social cards drawn ahead of time (b7a3117)
* feature icons in the API, on firearm records and as a catalogue (24c16ee)
* feature icons move into a firearm's media, behind an API key (001a4a6)
* load-carriage endpoint, the metabolic cost of marching with each firearm (280f8f3)
* question-led studies with open-access literature, live study runs, and peer_reviewed sources (90edb81)
* recoil, point-blank and ammo-load analyses, and agent runs as a page with a timeline and a chat (db7a61b)
* **sdk:** types for the new search filters, task numbers and research inputs (ad8c6f2)
* staff reaches the API through StaffEntrypoint; blog and staff drop the secret (7af4ea8)
* the catalogue repository and Redback's queue sync both ways through a GitHub App (cce0bb8)


### Fixed

* SDK types carry the spec's provenance, routes, author and verified fields (7a075cc)

## 0.7.1 (2026-09-22)


### Fixed

* **sdk-python:** the API key never follows a redirect off the API's origin (f8646f3)
* **sdk,sdk-python:** the models carry the fields the API now serves (925ad51)

## 0.7.0 (2026-09-22)


### Added

* build apps/site, serve ten fields as arrays, enforce the craft rules (bcec6f3)
* give the MCP the docs, report the daily allowance, retire three web pages (a5638f8)
* publish dated updates, and give the reasoning a page of its own (e7f1e80)

## 0.6.0 (2026-09-17)


### Added

* serve the API reference to code at /v1/docs (febef92)


### Fixed

* document GET /v1/data/tasks/summary, and test the docs resources in both SDKs (e17812f)
* require an Explorer key for /v1/docs (bccd31b)

## 0.5.0 (2026-09-17)


### Added

* **sdk:** workflow tools, MCP usage and manufacturer status in both SDKs (eefc1c2)

## 0.4.0 (2026-09-13)


### Added

* publish whether the reference is still true, and run the cURL samples (7803ed0)

## [0.3.0] - 2026-09-13

### Changed

- **`FavoriteFirearm` was corrected to what `GET /v1/me/favorites` actually returns.** It carried `firearm_id` and `created_at`; the endpoint has never sent `created_at`. The model is now the firearm record the endpoint answers under its own column names: `id`, `firearm_id`, `favorited_at`, `name`, `manufacturer_id`, `manufacturer_name`, `category_id`, `category_name`, `status`, `year_introduced`, `action_type`, `country_of_origin`, `svg_line_art_url`, `model_3d_url`, `favorite_count`, `images`. A breaking change to the model rather than to the payload: the bytes are unchanged, so only the attribute names you read need updating. Running the documented examples against the live API is what surfaced it.

### Fixed

- `IMAGE_TYPES` gains the labels the API actually stores: `gallery`, `primary`, `thumbnail`, `render`, `profile`, `angle` and `detail`. `gallery` is the default an upload lands on, and its absence made a correct value fail validation.

## [0.2.2] - 2026-09-12

### Added
- `source_kinds` (a list of `SourceCitation`: `url`, `kind`) and `best_source_kind` on `Provenance`, with the `SourceKind` Literal and `SOURCE_KINDS` tuple (strongest first: `manufacturer`, `standards_body`, `government`, `reference`, `aggregator`, `press`, `retailer`, `community`, `other`). Each cited page is classed on the API's source hierarchy; weigh a figure by `best_source_kind`, never by `len(sources)`.

## [0.2.1] - 2026-09-12

### Added
- `provenance` on `Firearm` (detail), `Caliber` and `AttachmentDetail`, with the `Provenance` model: `sources`, `data_confidence`, `verified_at`, `verified_fields`, `spec_source`, `updated_at`, `version`.
- `source: Optional[FitSource]` on `AttachmentFit` and `AttachmentFirearmFit`: the weakest evidence behind a fit (`curated`, `universal`, `inferred`, `inherited:parent`, `inherited:platform`).
- Every closed vocabulary the API serves, generated from the API source into `gunspec.types.vocabulary`: `FIREARM_STATUSES`, `FIREARM_ACTION_TYPES`, `ATTACHMENT_STATUSES`, `MEDIA_KINDS`, `IMAGE_TYPES`, `SCHEMATIC_TYPES`, `TICKET_STATUSES`, `TICKET_PRIORITIES`, `TICKET_CATEGORIES`, `REPORT_ISSUE_TYPES`, `REPORT_STATUSES`, `INTERFACE_SOURCES`, `FIT_TYPES`, `FIT_SOURCES`, `GAME_ARCHETYPES`, `CHANGELOG_CATEGORIES`, `NOTICE_VARIANTS`, `OFFER_STATUSES`, `OFFER_TARGET_KINDS`, `ADOPTION_TYPES`, each a tuple beside a `Literal` of the same name (`FirearmStatus`, `FitSource` ...). The models use the Literals.
- Models for shapes that were `Dict[str, Any]`: `AttachmentDetail`, `StandardRef`, `CaliberRating`, `FirearmAttachments`, `FirearmAttachmentsGroup`, `AttachmentFirearmFit`, `InterfaceFirearm`, `PlatformInterface`, `OfferVendor`, `UnmatchedOffer`, `InlineMediaItem`, `ResolveManyResult`, `FirearmSchematic`, `WebhookEndpointCreated`.
- Caliber geometry: `shoulder_diameter_mm`, `rim_diameter_mm`, `rim_thickness_mm`, `bullet_length_mm`, `case_shape`, `case_material`, `projectile_kind`, `bullet_profile`, `closure`, `marking_color`, `marking_meaning`, `spec_source`, `spec_standard`, `data_confidence`, `verified_at`, `verified_fields`, `version` on `Caliber` (with `CaseShape`, `CaseMaterial`, `ProjectileKind`, `BulletProfile`, `Closure`, `MarkingColor`, `SpecStandard` Literals), and the drawing fields on `FirearmCaliberEntry`.
- `version` on `Firearm`, `FirearmListItem` and `Manufacturer`; `updated_at` and `images` on `FirearmListItem`; `schematics` on `FirearmDetail`; `kind`, `storage`, `author`, `source_url`, `alt`, `width`, `height`, `sort_order` on `FirearmImage`.
- `tests/unit/test_types_mirror.py`: every property on the API's OpenAPI schema for a response exists on the corresponding pydantic model, and every Literal-typed field matches the schema's enum.

### Fixed
Model corrections where a field disagreed with the API, found by the mirror test. None changes what the API sends.
- `Firearm.status`, `FirearmListItem.status`, `FirearmVariant.status` are `FirearmStatus` (`out_of_production`, `in_service`, `limited_production` were not listed anywhere).
- `Firearm.has_3d_model` is an `int`, never None.
- `FirearmImage.type` is `ImageType`; `FitVia.source` and `FirearmInterface.source` are `InterfaceSource`; `PlatformDetail.interfaces` is typed.
- `WebhookEndpoint` no longer requires `secret` (only `WebhookEndpointCreated` carries it); `WebhookTestResult` is `delivered`, `http_status`, `error`.
- `SupportTicket` gained `reply_count` and `closed_at`, `description` is optional on list rows, `priority` and `status` are Literals; `SupportTicketReply` dropped `is_staff`, which the API never sent.
- `DataReport` carries `reviewed_at` rather than `updated_at`; `issue_type` and `status` are Literals; `references` defaults to an empty list.
- `SiteNotice.variant` is `NoticeVariant`; `FirearmMedia.kind` is `MediaKind`; `VendorOffer.target_kind` and `status` are `OfferTargetKind` and `OfferStatus`, `source` defaults to `feed`.

## [0.2.0] - 2026-09-11

### Added
- Resources: `attachments`, `interfaces`, `platforms`, `vendor`; `firearms.resolve`, `resolve_many`, `media_catalog`, `list_media`, `get_media`, `download_media`, `get_image_asset`, `get_model`, `get_offers`, `get_interfaces`, `get_attachments`; `content.list_notices`. Sync and async.
- Errors carry `reason`, `details`, `retry_after` and `action`, stringify as `Name(status REASON): message [request_id=...]` and serialise with `to_dict()`; new `ConflictError` (409), `PayloadTooLargeError` (413, `max_bytes`), `ServiceUnavailableError` (503), `ConfigurationError`; `PermissionDeniedError.required_tier`, `RateLimitError.is_daily_cap`.
- `ERROR_REASONS` and `WEBHOOK_EVENT_TYPES`, generated from the API source by `scripts/sync_api_contracts.py`.
- `etag_cache` option: conditional requests with `If-None-Match`, a 304 served from the held body with `from_cache=True`; `ETagStore` and `MemoryETagStore`; `etag` and `cache_control` on every response; `request_conditional` on both transports.
- `auth_scheme="bearer"`; an explicit `api_key=None` for anonymous use (the environment is not read); `allow_insecure`.
- Transport: `request_raw`, `get_text`, `get_bytes` (follows the CDN redirect), `resolve_redirect`, `url_for`, `patch`, `is_authenticated`; `GunSpec.http` for endpoints the resources do not cover.
- Webhook verification: `verify_webhook_signature`, `construct_webhook_event`, `sign_webhook_payload`, `parse_signature_header`, `WEBHOOK_HEADERS`.
- Typed surface: every resource method takes the matching `TypedDict` from `gunspec.types.params` and returns `APIResponse[Dict[str, Any]]` / `PaginatedResponse[Dict[str, Any]]`; the package passes `mypy --strict`.
- `types.models` and `types.params` split into domain packages; `_core._http` package (base, sync, async).
- Integration suite against a live API (`tests/integration`), a README smoke runner (`scripts/smoke_readme.py`), and `examples/`.
- `LICENSE` and this changelog ship in the sdist and wheel; `__version__` is read from package metadata so `pyproject.toml` is the only place the version lives.

### Changed
- Retries honour `Retry-After` on 429 and 503, never retry a spent daily cap, and refuse to sleep past `RetryConfig.max_retry_after_s` (default 30 s).
- A key is refused over plain `http://` to any host but localhost; `repr(client)` masks the key.
- `PaginatedResponse` gained `per_page` and optional `meta`.
- Pydantic model fields use `Optional[...]` rather than `X | None`, so the models build on Python 3.9.

### Fixed
- Endpoints whose body is a list (`get_variants`, `get_similar`, `get_offers`, `interfaces.list`, `vendor.shops`, the statistics lists ...) are annotated `APIResponse[List[Dict[str, Any]]]` so a type checker sees the list.
- `ammunition.get_bullet_svg` parsed an SVG as JSON and returned nothing.
- `favorites.list_ids` is documented as returning `{"ids": [...]}`; `FavoriteIds` model added.
- A caller-supplied empty `MemoryETagStore` was treated as "no cache" because the store is falsy when empty.

## [0.1.0] - 2026-08-22

Initial release: firearms, manufacturers, calibers, categories, stats, game, game stats, ammunition, countries, conflicts, content, collections, data quality, favorites, reports, support, webhooks, usage; sync and async clients; retry with backoff; auto-pagination.
