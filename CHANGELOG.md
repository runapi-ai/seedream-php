# Changelog

## [v0.5.0](https://github.com/runapi-ai/seedream-php/releases/tag/v0.5.0) - 2026-11-30

### Added
- Support the three public Seedream 5.5 model IDs, output resolution and background controls, and layer decomposition image limits and text recognition.


## [v0.4.0](https://github.com/runapi-ai/seedream-php/releases/tag/v0.4.0) - 2026-10-15

### Added
- Seedream 5 Pro edit accepts an optional background field; transparent keeps the transparent background of exactly one PNG source image and requires output_format png. Other Seedream edit models reject background.


## [v0.3.0](https://github.com/runapi-ai/seedream-php/releases/tag/v0.3.0) - 2026-09-30

### Changed
- Send request parameters to the service without local validation. Model ids and parameter values the service supports work without an SDK upgrade; static types and enum constants remain for completion.
  Migration: Invalid parameters now throw `ValidationException` built from the service's 400 response, including its status and message, instead of a `ValidationException` thrown locally before the request.


## [v0.2.0](https://github.com/runapi-ai/seedream-php/releases/tag/v0.2.0) - 2026-09-04

### Added
- Add Layer and BoundingBox types for decompose_layers responses. Layers now include z_index, bounding_box, name, and description when the model returns them.


## [v0.1.2](https://github.com/runapi-ai/seedream-php/releases/tag/v0.1.2) - 2026-08-12

### Added
- Add typed create, query, and polling support for Seedream layer decomposition tasks.


## [v0.1.1](https://github.com/runapi-ai/seedream-php/releases/tag/v0.1.1) - 2026-07-20

### Added
- Add optional Seedream 5-Lite `output_format` support with `png` and `jpeg` validation.
- Add Seedream 5 Pro text-to-image and edit-image support with contract validation.


## [v0.1.0](https://github.com/runapi-ai/seedream-php/releases/tag/v0.1.0) - 2026-06-25

### Added
- Publish the first RunAPI PHP Composer package release for `runapi-ai/seedream`.
- Include typed PHP client resources, package README, Apache-2.0 license, and Composer CI.
