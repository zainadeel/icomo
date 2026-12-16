# Changelog

All notable changes to `@ds-mo/icons` are documented here.

---

## [8.7.1](https://github.com/zainadeel/icomo/compare/v8.7.0...v8.7.1) (2026-12-16)


### Fixed

* **icons:** refresh camera icon artwork ([d9b9fa0](https://github.com/zainadeel/icomo/commit/d9b9fa0ed7cbe0498669caaed7d79f3826c677d8))
* **icons:** refresh camera icon artwork ([db889e1](https://github.com/zainadeel/icomo/commit/db889e1ad0f6eb438f43abc3f3ff6ba726bc8f5b))

## [8.7.0](https://github.com/zainadeel/icomo/compare/v8.6.0...v8.7.0) (2026-12-02)


### Added

* **icons:** add arrow enter icon ([669c1e8](https://github.com/zainadeel/icomo/commit/669c1e8be91fe829892638927e05e8fc8f86f3ba))
* **icons:** add arrow enter icon ([7fd3d14](https://github.com/zainadeel/icomo/commit/7fd3d14c7fb76a786f741d1e04559624e70639fd))

## [8.6.0](https://github.com/zainadeel/icomo/compare/v8.5.1...v8.6.0) (2026-11-06)


### Added

* **icons:** add table asterisk icon ([3232d8a](https://github.com/zainadeel/icomo/commit/3232d8a0ea3d3cf1dc3095828bf3d5b3178a5eaa))
* **icons:** add table asterisk icon ([c862b98](https://github.com/zainadeel/icomo/commit/c862b9854f54e76442b11bf8b424aee32ab588f4))

## [8.5.1](https://github.com/zainadeel/icomo/compare/v8.5.0...v8.5.1) (2026-11-05)


### Fixed

* **icons:** center workflow icon in its frame ([b424028](https://github.com/zainadeel/icomo/commit/b42402865a82be1a551cb7afcb2ebaaed50b2d19))
* **icons:** center workflow icon in its frame ([5f6841d](https://github.com/zainadeel/icomo/commit/5f6841d78c901b65bcf5b73997ed836e79b17bb2))

## [8.5.0](https://github.com/zainadeel/icomo/compare/v8.4.0...v8.5.0) (2026-11-04)


### Added

* **icons:** add paragraph mic icon ([31f525b](https://github.com/zainadeel/icomo/commit/31f525b271ad9f1cb2e55aecb9fa8b0e316b1131))
* **icons:** add paragraph mic icon ([9d558b1](https://github.com/zainadeel/icomo/commit/9d558b1dbb9245b132a7c2c96d7d38a9d2d94710))

## [8.4.0](https://github.com/zainadeel/icomo/compare/v8.3.0...v8.4.0) (2026-10-27)


### Added

* **icons:** add map check, circle, and fuel pump icons ([0ecdfd1](https://github.com/zainadeel/icomo/commit/0ecdfd1d90a65e17f84bd78f5c0d9131b5b6dd30))
* **icons:** add map check, circle, and fuel pump icons ([dc79c5c](https://github.com/zainadeel/icomo/commit/dc79c5c06e8e6757bdf4b65cdf48d03d27313472))

## [8.3.0](https://github.com/zainadeel/icomo/compare/v8.2.2...v8.3.0) (2026-10-26)


### Added

* **icons:** add box arrow up and down icons ([e18e65f](https://github.com/zainadeel/icomo/commit/e18e65f89ad1c8b462b32d344a1bee0edbd3e956))
* **icons:** add box arrow up and down icons ([f07f87a](https://github.com/zainadeel/icomo/commit/f07f87a56b1c996ee23cbdfd4ccfd86b2db88653))

## [8.2.2](https://github.com/zainadeel/icomo/compare/v8.2.1...v8.2.2) (2026-10-13)


### Fixed

* **icons:** restore canonical AUX name ([002b186](https://github.com/zainadeel/icomo/commit/002b186a6ef69ef45a0b38f0a48225174d08e115))
* **icons:** restore canonical AUX name ([68c84fc](https://github.com/zainadeel/icomo/commit/68c84fcaab10c7e4cf258d63f83a91adbbb84828))

## [Unreleased]

### Added

- **icons:** `ArrowEnter` — corner arrow pointing left from a right-hand vertical, for the Enter/Return action, with `enter`, `return`, `submit`, `carriage-return`, `line-break`, and `newline` search aliases. Total: **457 icons** (406 system + 32 flags + 19 map).
- **icons:** `TableAsterisk` — table grid with an asterisk, for freezing/pinning table columns, with `freeze-columns` / `frozen-columns`, `pin-columns`, `lock-columns`, and `sticky-columns` search aliases. Total: **456 icons** (405 system + 32 flags + 19 map).
- **icons:** `ParagraphMic` — text lines with a microphone, with `transcript` / `transcription`, `dictation`, and `voice-to-text` / `speech-to-text` search aliases. Total: **455 icons** (404 system + 32 flags + 19 map).
- **map:** `MapCheck`, `MapCircle`, and `MapFuelPump` — checkmark, ring, and fuel-pump marker glyphs, with `done` / `complete`, `ring` / `stop`, and `gas-station` / `fuel-stop` search aliases. Total: **454 icons** (403 system + 32 flags + 19 map).
- **icons:** `BoxArrowDown` and `BoxArrowUp` — archive box with a down / up arrow, with `archive` / `unarchive`, `pack` / `unpack`, `store` / `restore`, and `box-down` / `box-up` search aliases. Total: **451 icons** (403 system + 32 flags + 16 map).

### Fixed

- Restore `AUX` as the canonical icon name to match Figma, correcting the
  accidental `AUX` → `AUX1` rename in 8.0.0. Keep `AUX1` as a compatibility
  export for React and SVG strings, including direct imports, sprite ID `aux1`,
  and standalone `AUX1.svg`. The icon browser and metadata list only `AUX`,
  with `aux1` retained as a search alias. Icon count remains 449.
- **Downstream:** Existing CompoMo `AUX1` imports continue to work; no peer
  dependency bump is required. New consumers should use `AUX`.

## [8.2.1](https://github.com/zainadeel/icomo/compare/v8.2.0...v8.2.1) (2026-10-01)


### Fixed

* **icons:** refresh entity person icons ([7691941](https://github.com/zainadeel/icomo/commit/76919416d6cb7a5f7e80029e4473ae0b4613353e))
* **icons:** refresh entity person icons ([121e875](https://github.com/zainadeel/icomo/commit/121e875de3409ec1cd82a8d09b1e1a9bbc214395))

## [8.2.0](https://github.com/zainadeel/icomo/compare/v8.1.2...v8.2.0) (2026-10-01)


### Added

* **icons:** add brackets document icon ([ffa10a2](https://github.com/zainadeel/icomo/commit/ffa10a2ea737fbf6fc71076a54a5e88722631e5b))
* **icons:** add brackets document icon ([2bd39de](https://github.com/zainadeel/icomo/commit/2bd39de88bc6c3d324c235f9d37448ca94fa1f48))

## [8.1.2](https://github.com/zainadeel/icomo/compare/v8.1.1...v8.1.2) (2026-09-28)


### Fixed

* **docs:** align header layout and theme preferences ([#112](https://github.com/zainadeel/icomo/issues/112)) ([fb4a262](https://github.com/zainadeel/icomo/commit/fb4a2629854969836a897541ecf49cbd8d3c133d))

## [8.1.1](https://github.com/zainadeel/icomo/compare/v8.1.0...v8.1.1) (2026-09-16)


### Fixed

* **icons:** refine MapEntityAsset glyph ([763db2e](https://github.com/zainadeel/icomo/commit/763db2efc3e979e009c09e55564da3ca451af559))
* **icons:** refine MapEntityAsset glyph ([8110ce9](https://github.com/zainadeel/icomo/commit/8110ce90a53a2fa9ee4430a6793ed63709bb3611))

## [8.1.0](https://github.com/zainadeel/icomo/compare/v8.0.0...v8.1.0) (2026-09-14)


### Added

* **icons:** add 16 map icons ([50c2b8d](https://github.com/zainadeel/icomo/commit/50c2b8d72ca4c6d55521de35a74a6f2d5d7edea8))
* **icons:** add map icon category ([ddb9639](https://github.com/zainadeel/icomo/commit/ddb963961ff6f4a23e7f136b590aa0a43931023c))
* **icons:** add map icon category with 16 icons ([fc8fb14](https://github.com/zainadeel/icomo/commit/fc8fb14eda6dbfe8d1fafe85820f2c61ef4102d4))

## [8.0.0](https://github.com/zainadeel/icomo/compare/v7.0.1...v8.0.0) (2026-09-14)


### ⚠ BREAKING CHANGES

* **icons:** 68 icons renamed and 4 removed. Consumers using ds-icon name="OldName" or importing the old PascalCase exports must update. MarkRead -> ParagraphCheck, SharePaperplane -> PaperplaneSend, OverviewAI removed with no replacement, WifiVerticalFilled -> WifiVertical. WifiVertical consumers get no build error but will see changed artwork. DOWNSTREAM: bump @ds-mo/ui peerDependency @ds-mo/icons to >=8.0.0 and update src/wc/components/Icon/system-icon-catalog.ts + public/r/icon.json, which hardcode every icon name.
* **icons:** the `@ds-mo/icons/pdf/*` subpath export and the `build:pdf` script are removed. Use the source SVGs in an Xcode asset catalog instead.

### Added

* **icons:** add standalone svg export for native consumers ([a3d85e0](https://github.com/zainadeel/icomo/commit/a3d85e03acf220041f79452040b8cd5dea049736))
* **icons:** figma naming pass — rename 68 icons, remove 4, add 2 ([09c3271](https://github.com/zainadeel/icomo/commit/09c3271d7076661aeed4b68b97a58b0dfdd8cdb3))
* **icons:** remove pdf export pipeline ([5a2947b](https://github.com/zainadeel/icomo/commit/5a2947b61caa5d725be0d470838db26156f7b5ca))


### Documentation

* correct stale icon counts in readme meta example ([34e9a15](https://github.com/zainadeel/icomo/commit/34e9a15a6b4789a1428dc678ddb43cf7315e2a3d))

## [Unreleased]

### ⚠ Breaking

* **icons:** Figma naming pass — 68 icons renamed to a consistent noun-first convention (`SquareCheck` → `CheckSquare`, `CircleExclamation` → `ExclamationCircle`, `Subtract*` → `Minus*`, `Volume*` → `Speaker*`, `*Disabled` → `*Strikethrough`). Every old name is seeded as an alias on its new icon, so alias/kebab search keeps resolving — but the PascalCase exports are gone.
* **icons:** removed 4 icons. `MarkRead` and `SharePaperplane` were duplicates; use `ParagraphCheck` and `PaperplaneSend` instead. `OverviewAI` is removed with no replacement.
* **icons:** `WifiVertical` keeps its name but now carries the former `WifiVerticalFilled` artwork; the old outline drawing is retired and the `WifiVerticalFilled` export is gone. **Consumers of `WifiVertical` will not see a build error — the icon silently changes appearance.**
* **pdf:** removed the per-icon PDF export, the `./pdf/*` subpath export, and the `build:pdf` script. Xcode 12+ reads SVG natively — use the new `./svg-files/*` export instead.

### Added

* **icons:** `BracketsDocument` — document inside scan brackets, with `document-scan`, `scan-document`, `file-scan`, and `ocr` search aliases. Total: **449 icons** (401 system + 32 flags + 16 map).

* **icons:** `Android` (outline counterpart to `AndroidFilled`) and `Triangle` (outline counterpart to `TriangleFilled`)
* **svg-files:** standalone `dist/svg-files/<Name>.svg` — a flat, collision-free file per icon for Xcode asset catalogs and other native tools, exposed as `./svg-files/*` and regenerable via `npm run build:svg`

### Changed

* **icons:** refreshed artwork for `EntityPerson` and `EntityPersonFilled`.
* **icons:** refreshed artwork (same names, no action needed) — `Bookmark`, `Cloud`, `Folder`, `FolderFilled`, `FuelPump`, `GaugeTemperature`, `HandHeart`, `List`, `Pencil`, `Printer`, `PunchCard`
* Icon count: **432** (400 system + 32 flags)

### Downstream

* Bump CompoMo `peerDependencies["@ds-mo/icons"]` to `^8.0.0`.
* CompoMo's `src/wc/components/Icon/system-icon-catalog.ts` hardcodes every icon name as a lazy import and `public/r/icon.json` mirrors it — **all 68 renames and 4 removals must be applied there**, or those entries fail to resolve at runtime.
* Update any `ds-icon name="OldName"` usages in stories, registry, and PanelNav samples.

<details>
<summary>Full rename list (68)</summary>

* `AI` → `AIAsterisk`
* `AINew` → `AICompass`
* `ArrowPath` → `PathArrow`
* `ArrowsDiffDisabled` → `ArrowsDiffStrikethrough`
* `AUX` → `AUX1`
* `Avatar` → `PersonCircle`
* `BellCircle` → `BellDot`
* `BellExclamation` → `ExclamationBell`
* `CameraA` → `DeviceCameraCeiling`
* `CameraB` → `Camera`
* `CircleArrow` → `ArrowCircle`
* `CircleArrowsDiff` → `ArrowsDiffCircle`
* `CircleArrowsDiffDisabled` → `ArrowsDiffCircleStrikethrough`
* `CircleExclamation` → `ExclamationCircle`
* `CircleExclamationFilled` → `ExclamationCircleFilled`
* `CircleFastForward` → `FastForwardCircle`
* `CirclePlay` → `PlayCircle`
* `CircleQuestion` → `QuestionCircle`
* `Cluster` → `CircleDiamond`
* `DotPath` → `PathDot`
* `Drag` → `DragDots`
* `Engine` → `CombustionEngine`
* `Enter` → `KeyEnter`
* `EntityDriver` → `EntityPerson`
* `EntityDriverFilled` → `EntityPersonFilled`
* `ErrorTriangle` → `ExclamationTriangle`
* `ErrorTriangleFilled` → `ExclamationTriangleFilled`
* `ErrorTriangleSimpleFilled` → `TriangleFilled`
* `EyeDisabled` → `EyeStrikethrough`
* `LeftTurnSignal` → `TurnSignalLeft`
* `LetterB` → `LetterBCircle`
* `LetterC` → `LetterCCircle`
* `LetterI` → `LetterICircle`
* `License` → `LicenseCard`
* `LocationPinDisabled` → `LocationPinStrikethrough`
* `Logs` → `DocumentLogs`
* `LogsMagnifyingGlass` → `DocumentLogsMagnifyingGlass`
* `Messaging` → `MailMessage`
* `MicMute` → `MicStrikethrough`
* `OctagonSubtract` → `MinusOctagon`
* `PersonFrame` → `PersonSquare`
* `PhoneDisconnect` → `PhoneStrikethrough`
* `PuzzleJoined` → `PuzzleTwo`
* `RightTurnSignal` → `TurnSignalRight`
* `ShareCircles` → `Share`
* `ShareCirclesFilled` → `ShareFilled`
* `SquareArrowTopRight` → `ArrowTopRightSquare`
* `SquareCheck` → `CheckSquare`
* `SquareCheckFilled` → `CheckSquareFilled`
* `SquareDollar` → `DollarSquare`
* `SquareDollarFilled` → `DollarSquareFilled`
* `SquarePencil` → `PencilSquare`
* `SquarePlus` → `PlusSquare`
* `SquareSubtract` → `MinusSquare`
* `SquareSubtractFilled` → `MinusSquareFilled`
* `Street` → `MapStreet`
* `Subtract` → `Minus`
* `SubtractCircle` → `MinusCircle`
* `SubtractCircleFilled` → `MinusCircleFilled`
* `Volume` → `Speaker`
* `VolumeFilled` → `SpeakerFilled`
* `VolumeMute` → `SpeakerStrikethrough`
* `VolumeMuteFilled` → `SpeakerStrikethroughFilled`
* `WifiVerticalFilled` → `WifiVertical`
* `WifiVerticalFilledDisabled` → `WifiVerticalStrikethrough`
* `WorkflowA` → `PathNodes`
* `WorkflowB` → `Workflow`
* `ZoomBackOut` → `ArrowZoomBack`

</details>


## [7.0.1](https://github.com/zainadeel/icomo/compare/v7.0.0...v7.0.1) (2026-09-02)


### Documentation

* improve shadcn onboarding ([9fdd18b](https://github.com/zainadeel/icomo/commit/9fdd18b36331d900104f3101bf3a5e7735ac0b9f))

## [7.0.0](https://github.com/zainadeel/icomo/compare/v6.6.0...v7.0.0) (2026-08-14)


### ⚠ BREAKING CHANGES

* **icons:** rename GroupBy to SectionList and refresh artwork ([#100](https://github.com/zainadeel/icomo/issues/100))

### Added

* **icons:** rename GroupBy to SectionList and refresh artwork ([#100](https://github.com/zainadeel/icomo/issues/100)) ([93e46d3](https://github.com/zainadeel/icomo/commit/93e46d3d482d73412e94deed02efaf677f58e370))

## [Unreleased]

### Breaking

* **icons:** rename `GroupBy` → `SectionList` and refresh its SVG artwork — old name seeded as the `group-by` alias

### Downstream

* Bump CompoMo `peerDependencies["@ds-mo/icons"]` to `^7.0.0` and update any `ds-icon name="GroupBy"` usages to `name="SectionList"`

## [6.6.0](https://github.com/zainadeel/icomo/compare/v6.5.0...v6.6.0) (2026-08-11)


### Added

* **icons:** add ChevronDownUp icon ([#98](https://github.com/zainadeel/icomo/issues/98)) ([b5b69c1](https://github.com/zainadeel/icomo/commit/b5b69c1d43906bec04b2bae074be90dc4e8f17ca))

## [6.5.0](https://github.com/zainadeel/icomo/compare/v6.4.0...v6.5.0) (2026-08-06)


### Added

* **icons:** add BracketsCircle, ShieldPerson icons ([#96](https://github.com/zainadeel/icomo/issues/96)) ([11c61f8](https://github.com/zainadeel/icomo/commit/11c61f87ff3b23cc189d3b963bfa5adcaebce823))

## [6.4.0](https://github.com/zainadeel/icomo/compare/v6.3.0...v6.4.0) (2026-07-22)


### Added

* **icons:** add PersonGroupThree icon, refresh BuildingPublic artwork ([#92](https://github.com/zainadeel/icomo/issues/92)) ([a0e0caa](https://github.com/zainadeel/icomo/commit/a0e0caac9c9d139ec3c388cfcc63e7e88bd8b9eb))

## [Unreleased]

### Added

* **icons:** add ChevronDownUp icon

## [6.3.0](https://github.com/zainadeel/icomo/compare/v6.2.0...v6.3.0) (2026-07-20)


### Added

* **icons:** add HandHeart icon ([#90](https://github.com/zainadeel/icomo/issues/90)) ([6a43874](https://github.com/zainadeel/icomo/commit/6a43874921135b4f6569f331b5dff3070f2a97e0))

## [6.2.0](https://github.com/zainadeel/icomo/compare/v6.1.2...v6.2.0) (2026-07-11)


### Added

* harden icon metadata contracts ([#88](https://github.com/zainadeel/icomo/issues/88)) ([8100270](https://github.com/zainadeel/icomo/commit/8100270d864ee14a45ce0fbe7311e6ba21bb6164))

## [6.1.2](https://github.com/zainadeel/icomo/compare/v6.1.1...v6.1.2) (2026-07-08)


### Fixed

* **icons:** rename WiFiTower/WiFiHorizontal to Wifi casing ([#86](https://github.com/zainadeel/icomo/issues/86)) ([a991116](https://github.com/zainadeel/icomo/commit/a991116496e1a2cb5c0065f5bda1b4038383450a))

## [6.1.1](https://github.com/zainadeel/icomo/compare/v6.1.0...v6.1.1) (2026-07-03)


### Fixed

* **docs:** use vector SVG favicon instead of pixel trace ([#84](https://github.com/zainadeel/icomo/issues/84)) ([87d837a](https://github.com/zainadeel/icomo/commit/87d837a7077f498c256df505b96990dc779e8bce))

## [6.1.0](https://github.com/zainadeel/icomo/compare/v6.0.3...v6.1.0) (2026-07-03)


### Added

* **docs:** add package favicon with system dark mode ([#82](https://github.com/zainadeel/icomo/issues/82)) ([198e6f2](https://github.com/zainadeel/icomo/commit/198e6f2de8f4e1fcdba9364ef2d33f41a39f34dd))

## [6.0.3](https://github.com/zainadeel/icomo/compare/v6.0.2...v6.0.3) (2026-07-03)


### Fixed

* **ci:** use valid wretry.action tag for Pages deploy ([#80](https://github.com/zainadeel/icomo/issues/80)) ([2e0c9ff](https://github.com/zainadeel/icomo/commit/2e0c9ff66bee985b0364d9362542142027c902c6))

## [6.0.2](https://github.com/zainadeel/icomo/compare/v6.0.1...v6.0.2) (2026-07-03)


### Documentation

* update icon counts and alias review ([#78](https://github.com/zainadeel/icomo/issues/78)) ([38c04da](https://github.com/zainadeel/icomo/commit/38c04da0357b9e2035606daac268d641ae060164))

## [6.0.1](https://github.com/zainadeel/icomo/compare/v6.0.0...v6.0.1) (2026-07-03)


### Fixed

* **ci:** deploy icon browser to Pages only after successful npm publish ([#75](https://github.com/zainadeel/icomo/issues/75)) ([5b51537](https://github.com/zainadeel/icomo/commit/5b5153798ac6c79c68276bf5488796f4ab049761))

## [6.0.0](https://github.com/zainadeel/icomo/compare/v5.0.1...v6.0.0) (2026-06-15)


### ⚠ BREAKING CHANGES

* **icons:** rename DoorSensor → DeviceDoorSensor, TwoDevices → DeviceMobileTwo ([#71](https://github.com/zainadeel/icomo/issues/71))

### Added

* **icons:** rename DoorSensor → DeviceDoorSensor, TwoDevices → DeviceMobileTwo ([#71](https://github.com/zainadeel/icomo/issues/71)) ([31ac5d2](https://github.com/zainadeel/icomo/commit/31ac5d2cc5c0434e93b4412804f370fb76aef71e))

## [5.0.1](https://github.com/zainadeel/icomo/compare/v5.0.0...v5.0.1) (2026-06-12)


### Documentation

* **agents:** add downstream coordination rules for CompoMo and apps ([#68](https://github.com/zainadeel/icomo/issues/68)) ([884da82](https://github.com/zainadeel/icomo/commit/884da8262e3408986fddad5eff98af6bd7a8b5a9))

## [5.0.0](https://github.com/zainadeel/icomo/compare/v4.4.0...v5.0.0) (2026-06-12)


### ⚠ BREAKING CHANGES

* **icons:** rename device icons with Device prefix, add DeviceTablet ([#66](https://github.com/zainadeel/icomo/issues/66))

### Added

* **icons:** rename device icons with Device prefix, add DeviceTablet ([#66](https://github.com/zainadeel/icomo/issues/66)) ([73c70d2](https://github.com/zainadeel/icomo/commit/73c70d2132df6a5505f934fc4a9a34d0a6d9ba24))

## [4.4.0](https://github.com/zainadeel/icomo/compare/v4.3.1...v4.4.0) (2026-06-02)


### Added

* **build:** add iOS PDF export (dist/pdf/) ([#64](https://github.com/zainadeel/icomo/issues/64)) ([e79e93a](https://github.com/zainadeel/icomo/commit/e79e93a51b938b7b61afb32190c497a55f247b5d))

## [Unreleased]

### Added

* **icons:** add HandHeart icon
* **icons:** add DeviceTablet icon

### Changed

* **icons:** refresh device icon SVG paths (`Devices` and renamed device icons)

### Breaking

* **icons:** rename device icons with `Device` prefix — `AIDashcamPlus` → `DeviceAIDashcamPlus`, `AssetTracker` → `DeviceAssetTracker`, `Dashcam` → `DeviceDashcam`, `DashcamLiveStream` → `DeviceDashcamLiveStream`, `DVR` → `DeviceDVR`, `Mobile` → `DeviceMobile`, `Omnicam` → `DeviceOmnicam`, `Sensor` → `DeviceSensor`, `VehicleGateway` → `DeviceVehicleGateway`; old names seeded as aliases

## [4.3.1](https://github.com/zainadeel/icomo/compare/v4.3.0...v4.3.1) (2026-05-22)


### Documentation

* **agents:** document meta.json as the fast icon lookup index ([#62](https://github.com/zainadeel/icomo/issues/62)) ([d5d7f61](https://github.com/zainadeel/icomo/commit/d5d7f61702fe23a5f8ac8ed91ac5244cd7e6345e))

## [4.3.0](https://github.com/zainadeel/icomo/compare/v4.2.0...v4.3.0) (2026-05-19)


### Added

* **icons:** add SquareArrowTopRight icon ([#60](https://github.com/zainadeel/icomo/issues/60)) ([875471f](https://github.com/zainadeel/icomo/commit/875471f2deaf4d2915bdf71a29577e9c6eff330d))

## [4.2.0](https://github.com/zainadeel/icomo/compare/v4.1.0...v4.2.0) (2026-05-19)


### Added

* **icons:** add BellFilled icon ([#58](https://github.com/zainadeel/icomo/issues/58)) ([4011a19](https://github.com/zainadeel/icomo/commit/4011a192ff701bd7487e93715523b4c9d6724979))

## [Unreleased]

### Added

* **icons:** add BellFilled icon
* **icons:** add SquareArrowTopRight icon

## [4.1.0](https://github.com/zainadeel/icomo/compare/v4.0.0...v4.1.0) (2026-05-14)


### Added

* **icons:** add HandOpen and SquareDottedMinus icons, update MessageBubble ([#56](https://github.com/zainadeel/icomo/issues/56)) ([29c5bd8](https://github.com/zainadeel/icomo/commit/29c5bd8828fd683ff281ca9e9c7f76cad2d8b452))

## [4.0.0](https://github.com/zainadeel/icomo/compare/v3.0.0...v4.0.0) (2026-05-12)


### ⚠ BREAKING CHANGES

* **icons:** rename lightning to bolt, update svg paths ([#54](https://github.com/zainadeel/icomo/issues/54))

### Added

* **icons:** rename lightning to bolt, update svg paths ([#54](https://github.com/zainadeel/icomo/issues/54)) ([cf3f70e](https://github.com/zainadeel/icomo/commit/cf3f70e50e2e2340266d1b0906dbab73de627f15))

## [3.0.0](https://github.com/zainadeel/icomo/compare/v2.1.0...v3.0.0) (2026-05-12)


### ⚠ BREAKING CHANGES

* **icons:** rename MapA→MapPin, MapB→MapPage, remove MapBBeta icons ([#52](https://github.com/zainadeel/icomo/issues/52))

### Added

* **icons:** rename MapA→MapPin, MapB→MapPage, remove MapBBeta icons ([#52](https://github.com/zainadeel/icomo/issues/52)) ([6ca0e34](https://github.com/zainadeel/icomo/commit/6ca0e3486fb6ec5f97fad33c8c0c6171d3a61d8f))

## [Unreleased]

### Added

* **icons:** add HandOpen and SquareDottedMinus icons

### Changed

* **icons:** update MessageBubble svg path

### Breaking

* **icons:** rename `MapA` → `MapPin`, `MapB` → `MapPage`; remove `MapBBetaBottom` and `MapBBetaTop`; update `MapPage` SVG — old names seeded as aliases

## [2.1.0](https://github.com/zainadeel/icomo/compare/v2.0.2...v2.1.0) (2026-05-12)


### Added

* **icons:** add KeyShift and KeyCmd keyboard modifier key icons ([#50](https://github.com/zainadeel/icomo/issues/50)) ([0eb64f6](https://github.com/zainadeel/icomo/commit/0eb64f6161d2a08244c550fe2d24e787af0e8fba))

## [2.0.2](https://github.com/zainadeel/icomo/compare/v2.0.1...v2.0.2) (2026-05-11)


### Fixed

* **icons:** refresh dot and dotfilled to smaller circle geometry ([#48](https://github.com/zainadeel/icomo/issues/48)) ([0210db2](https://github.com/zainadeel/icomo/commit/0210db2b236b42f0a2d6fe1e0fe40a139f070134))

## [2.0.1](https://github.com/zainadeel/icomo/compare/v2.0.0...v2.0.1) (2026-05-07)


### Fixed

* **icons:** refresh chevron-up-down paths ([#46](https://github.com/zainadeel/icomo/issues/46)) ([1ff0e3e](https://github.com/zainadeel/icomo/commit/1ff0e3e540b9a0c502523ca9ee2d5f575142b671))

## [2.0.0](https://github.com/zainadeel/icomo/compare/v1.2.0...v2.0.0) (2026-05-04)


### ⚠ BREAKING CHANGES

* **icons:** add cursor-pointer plus/minus, refresh cursor-pointer, drop paperplane-marker ([#42](https://github.com/zainadeel/icomo/issues/42))

### Added

* **icons:** add cursor-pointer plus/minus, refresh cursor-pointer, drop paperplane-marker ([#42](https://github.com/zainadeel/icomo/issues/42)) ([f1aca2b](https://github.com/zainadeel/icomo/commit/f1aca2bfb5ea916b1db66a79c695c55c27919e34))

## [1.2.0](https://github.com/zainadeel/icomo/compare/v1.1.0...v1.2.0) (2026-04-28)


### Added

* **icons:** add DVR icon ([#39](https://github.com/zainadeel/icomo/issues/39)) ([8fbf99e](https://github.com/zainadeel/icomo/commit/8fbf99e138d83a90ba2401c1c4f2464aacaaea98))

## [1.1.0](https://github.com/zainadeel/icomo/compare/v1.0.1...v1.1.0) (2026-04-24)


### Added

* **docs:** add per-icon action menu with png/svg downloads ([#37](https://github.com/zainadeel/icomo/issues/37)) ([efdb6fc](https://github.com/zainadeel/icomo/commit/efdb6fc8d3564416eb9a2e0bd32c1db4f005fd93))

## [1.0.1](https://github.com/zainadeel/icomo/compare/v1.0.0...v1.0.1) (2026-04-23)


### Fixed

* use auto-updating npm badge in readme ([#35](https://github.com/zainadeel/icomo/issues/35)) ([1204d03](https://github.com/zainadeel/icomo/commit/1204d034319b126d050ccc453254890bf612fa2a))

## [1.0.0](https://github.com/zainadeel/icomo/compare/v0.7.4...v1.0.0) (2026-04-23)


### Miscellaneous

* release v1.0.0 ([#32](https://github.com/zainadeel/icomo/issues/32)) ([bb407dd](https://github.com/zainadeel/icomo/commit/bb407dd7a0723a66dd4af04b1e2cd53ab976e581))

## [0.7.4](https://github.com/zainadeel/icomo/compare/v0.7.3...v0.7.4) (2026-04-23)


### Documentation

* refresh readme meta example and package homepage ([#28](https://github.com/zainadeel/icomo/issues/28)) ([144d81b](https://github.com/zainadeel/icomo/commit/144d81b06a094dd20d79d44f3e0fa456c16cf88d))

## [0.7.3](https://github.com/zainadeel/icomo/compare/v0.7.2...v0.7.3) (2026-04-22)


### Fixed

* raise sub-toolbar height to 48px to match header ([7ee4712](https://github.com/zainadeel/icomo/commit/7ee47127d0e506d82e4e3ed4eb9accd89f53dadd))
* raise sub-toolbar height to 48px to match header ([9636b5e](https://github.com/zainadeel/icomo/commit/9636b5e52c6836404b0623288c573ff2331f8c4f))

## [0.7.2](https://github.com/zainadeel/icomo/compare/v0.7.1...v0.7.2) (2026-04-17)


### Fixed

* upgrade npm in publish workflow to support OIDC trusted publishing ([ca1a16f](https://github.com/zainadeel/icomo/commit/ca1a16faf3be86cd9a24c18b45a14bedd4ae5a04))
* upgrade npm in publish workflow to support OIDC trusted publishing ([173415e](https://github.com/zainadeel/icomo/commit/173415e706d3274632a3dc9a71118863d221131c))

## [0.7.1](https://github.com/zainadeel/icomo/compare/v0.7.0...v0.7.1) (2026-04-17)


### Fixed

* use JSON.stringify for code-gen string escaping in svg-parser ([4f19585](https://github.com/zainadeel/icomo/commit/4f19585efccb7def3244ae77f7d04ec072e838a2))
* use JSON.stringify for code-gen string escaping in svg-parser ([c150a52](https://github.com/zainadeel/icomo/commit/c150a5282b614f182ce38d4388e522f5ebe81168))

## [0.7.0](https://github.com/zainadeel/icomo/compare/v0.6.0...v0.7.0) (2026-04-17)


### Fixed

* keep release-please tags as v0.7.0 not icons-v0.7.0 ([364b56f](https://github.com/zainadeel/icomo/commit/364b56facf399d7edfce7f876e61e583dee08463))
* keep release-please tags as v0.7.0 not icons-v0.7.0 ([115ba66](https://github.com/zainadeel/icomo/commit/115ba66ff7854aab79a5e896bce7956f86940e69))


### Documentation

* add AGENTS.md and CLAUDE.md for agent onboarding ([#16](https://github.com/zainadeel/icomo/issues/16)) ([05d1178](https://github.com/zainadeel/icomo/commit/05d1178ff865bb2dce2e8e42b31d33617ea0cc7d))


### Miscellaneous

* release 0.7.0 ([9968b8f](https://github.com/zainadeel/icomo/commit/9968b8f6bd1bbb479319b716ab8211c522103847))

## [0.6.0] — 2026-04-17

### Breaking changes

**6 icons renamed** — update any existing imports:

| Old name | New name |
|---|---|
| `MenuExpand` | `LeftExpand` |
| `MenuExpandB` | `LeftExpandB` |
| `MenuCollapse` | `LeftCollapse` |
| `MenuCollapseB` | `LeftCollapseB` |
| `Circle` | `Dot` |
| `CircleFilled` | `DotFilled` |

**`Circle` and `CircleFilled` names reclaimed for a new visual.** The old small ring/disc icons now live as `Dot` / `DotFilled`; the reclaimed `Circle` / `CircleFilled` are a different (larger, general-purpose) shape. Consumers importing `{ Circle }` or `{ CircleFilled }` by name will render a different icon at 0.6.0 than at 0.5.0.

### Added

**13 new icons:**

- `Circle`, `CircleFilled` — new general-purpose circle shape (distinct from the old small ring, which is now `Dot` / `DotFilled`)
- `RightExpand`, `RightExpandB`, `RightCollapse`, `RightCollapseB` — right-side mirrors of the `Left*` sidebar toggles
- `Pin`, `ParagraphCheck`
- `SquareCheckFilled`, `SquareDollar`, `SquareFilled`, `SquareSubtractFilled`, `SubtractCircleFilled` — filled variants

Alias doc convention for direction-paired icons documented in `ICON_ALIASES_REVIEW.md` (e.g. `LeftExpand` has `expand-left`, `RightExpand` has `expand-right`). `Dot` ↔ `Circle` cross-aliases added so search matches both terms.

### Updated

SVG paths updated for 6 icons (visual refresh from Figma):

- `LeftExpand` (arrow shifted; existing imports continue to work)
- `Logout`
- `Volume`, `VolumeFilled`, `VolumeMute`, `VolumeMuteFilled`

### Summary

**422** icons total (390 system + 32 flag) — previously 409.

---

## [0.5.0] — 2026-04-16

### Added

- **Icon categories** — pipeline now supports multiple icon families with per-category normalization rules. Config lives in `scripts/utils/categories.mjs`.
- **Flag category** — 32 country flag icons (Austria, Belgium, Bulgaria, Canada, Croatia, Cyprus, Czech Republic, Denmark, Estonia, EU, Finland, France, Germany, Greece, Hungary, Ireland, Italy, Latvia, Lithuania, Luxembourg, Malta, Mexico, Netherlands, Poland, Portugal, Romania, Slovakia, Slovenia, Spain, Sweden, United Kingdom, United States).
- Flags exported as `FlagFrance`, `FlagUnitedStates`, etc. — prefixed for global uniqueness.
- Flag icons preserve every hex fill **and** wide-gamut `color(display-p3 ...)` values from source — no `currentColor` rewriting, no inline-style stripping.
- `createFlagIcon` factory — flag components omit the `color` prop (meaningless for multi-color icons) and tag the root `<svg>` with `data-category="flag"`.
- New subpath exports: `./flags`, `./flags/*`, `./svg/flags`, `./svg/flags/*`, `./createFlagIcon`.
- `meta.json` schema extended with a `categories` field: `{ system: {count, themeable}, flag: {count, themeable} }`. Each icon entry now includes `category`.
- Doc-site sub-toolbar with `All / System / Flags` tabs (TokoMo pattern).

### Changed

- `meta.json` icon entries gained a `category` field. Existing `name`, `kebab`, `aliases` fields unchanged.
- Total icon count: **409** (377 system + 32 flag).

### Non-breaking

All existing imports (`import { ArrowRight } from '@ds-mo/icons'`, `/icons/*`, `/svg`, `/svg/*`, `/sprite`, `/meta`) continue to work unchanged.

---

## [0.4.0] — 2026-04-15

### Added

- `./svg` and `./svg/*` subpath exports emitting raw SVG strings for framework-agnostic consumers (Angular, Vue, Svelte, web components, vanilla JS).

---

## [0.3.0] — 2026-04-15

### Added

- Per-icon sidecar JSONs (`src/icons/<IconName>.json`) with search aliases (Lucide-style).
- `./meta` subpath export — machine-readable manifest (`{version, count, icons: [{name, kebab, aliases}]}`).
- Doc-site search matches on aliases.
- `marker` alias added to 12 `Entity*` icons.

### Fixed

- `GuageTemperature` → `GaugeTemperature` typo.

---

## [0.2.0] — 2026-04-14

### Breaking changes

**13 icons renamed** — the `UI` suffix has been dropped to align with the updated Figma source. Update any existing imports accordingly.

| Old name | New name |
|---|---|
| `ArrowDownUI` | `ArrowDown` |
| `ArrowUpUI` | `ArrowUp` |
| `CheckDoubleUI` | `CheckDouble` |
| `CheckUI` | `Check` |
| `ChevronUpDownUI` | `ChevronUpDown` |
| `CrossUI` | `Cross` |
| `MinimizeUI` | `Minimize` |
| `PauseUI` | `Pause` |
| `PauseUIFilled` | `PauseFilled` |
| `VolumeMuteUI` | `VolumeMute` |
| `VolumeMuteUIFilled` | `VolumeMuteFilled` |
| `VolumeUI` | `Volume` |
| `VolumeUIFilled` | `VolumeFilled` |

### Updated

SVG paths updated for 9 icons (visual refresh from Figma):

- `AI`
- `ArrowDown` _(visual replaced by the former `ArrowDownUI` design — existing imports continue to work)_
- `ArrowUp` _(visual replaced by the former `ArrowUpUI` design — existing imports continue to work)_
- `Bell`
- `BellCircle`
- `BellExclamation`
- `BellRinging`
- `BellWifi`
- `Check` _(visual replaced by the former `CheckUI` design — existing imports continue to work)_

### Summary

377 icons total (previously 380).

---

## [0.1.0] — Initial release

- 380 SVG icons as tree-shakeable React components
- TypeScript definitions
- SVG sprite sheet
- GitHub Pages icon browser
