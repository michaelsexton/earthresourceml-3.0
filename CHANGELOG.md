# Changelog

All notable changes to the EarthResourceML (ERML) application schema.

## [3.0.0] – Unreleased

ERML 3.0 is a major revision of ERML 2.0. It is **not backwards compatible**: the namespace changes, it is built on GeoSciML 4.1 instead of GeoSciML 3.2, and several classes and properties have been added, moved, renamed or removed.

### How this list was produced

This changelog compares the published ERML 2.0 XML schemas (`earthresourceml.xsd`, `mine.xsd` and `mineralOccurrence.xsd` from the `tags/2.0/schema` folder of the [CGI-IUGS/earthresourceml](https://github.com/CGI-IUGS/earthresourceml) repository) with the ERML 3.0 schemas that ShapeChange generates from `erml.qea` (`xsd/INPUT/`).

Because the comparison is between XML schemas:

- **Cardinalities are as they appear in the XSD.** Where a property was required in 2.0 and is optional in 3.0, data that omits it is now valid.
- **Code lists are only partly covered.** The 2.0 schemas encode every code list property as `gml:ReferenceType` and don't name the code lists. Only code lists that are new or renamed alongside a property change are listed below.
- **Definitions and documentation** are not compared.

---

### Namespaces and dependencies

| | ERML 2.0 | ERML 3.0 |
|---|---|---|
| ERML namespace | `http://xmlns.earthresourceml.org/EarthResource/2.0` | `http://xmlns.earthresourceml.org/EarthResource/3.0` |
| Schema version | `2.0.0` | `3.0.0` |
| GeoSciML | GeoSciML 3.2: GeoSciML-Core (`gsml`), EarthMaterial (`gsmlem`), Utilities (`gsmlu`) | GeoSciML 4.1 GeoSciML-Basic (`gsmlb`) |
| Citations (`sourceReference`) | `gml:AbstractMetadataPropertyType` (ISO 19139 `gmd` imported) | `cit:CI_Citation_PropertyType` (ISO 19115-3), matching GeoSciML 4.1 |
| GML | GML 3.2 | GML 3.2, plus the GML 3.3 extended encoding rule schema (`gmlexr`) |
| SWE Common | SWE Common 2.0 | SWE Common 2.0 (unchanged) |

- `EarthResource` now extends `gsmlb:GeologicFeature`, which replaces `gsml:GeologicFeature`.
- **Earth materials:** properties that pointed to a choice of `gsmlem:RockMaterial`, `gsmlem:Mineral`, `gsmlem:OrganicMaterial` or `gsmlem:InorganicFluid` now point to the single abstract `gsmlb:EarthMaterial`. This affects `EarthResourceMaterial.material`, `MinedMaterial.material`, `MiningWaste.material` and `SupergeneProcess.material`.
- **Orientations:** `gsmlu:CGI_LinearOrientation` and `gsmlu:CGI_PlanarOrientation` are now `gsmlb:GSML_LinearOrientation` and `gsmlb:GSML_PlanarOrientation`.

---

### Summary of structural changes

- **The activity model is reworked.**
  - New abstract feature type `Activity` (a `MiningFeature`) holds what every activity shares: `activityDuration`, `oreProcessed`, `producedMaterial` and `producedWaste`.
  - `MiningActivity` now covers extraction only.
  - New `ProcessingActivity` covers processing, carried out at a new `ProcessingPlant` feature type.
- **Mine status now has a history.** It is recorded as a list of dated `MineStatus` values instead of a single status with one start and end date on the mine.
- **Ore estimates are now features in their own right.** The date, classification method and source of an estimate move from the `OreMeasure` data type to a new `OreMeasureObservation` feature type, which groups one or more `OreMeasure` values. `TotalProduction` is a new `OreMeasure` subtype.
- **Mineral-occurrence properties are moved down.** Five properties that described mineral deposits specifically move from the abstract `EarthResource` to `MineralOccurrence`.
- **Product commodity measures are restructured.** `Product.grade` and `Product.sourceCommodity` are replaced by a list of `ProductCommodityMeasure` values, so that each commodity in a product can have its own grade.
- **Mining waste measures are redesigned.** `MiningWasteMeasure` gains a classification method, date, source, estimation methods and commodity details, and its dimensions move to a new `WasteDimension` data type.
- **Shared properties are moved up.** `sourceReference`, `beginLifespanVersion` and `endLifespanVersion` move from `Mine` to `MiningFeature`. Every mining feature has them now: mines, mining waste, processing plants and activities.
- **Many properties are now optional.** A large number of properties that were required (minimum 1) in 2.0 are optional (minimum 0) in 3.0. See [Cardinality changes](#cardinality-changes).

---

### Added

#### New feature types
| Feature type | Package | Description |
|---|---|---|
| `Activity` *(abstract)* | Mine | Supertype of `MiningActivity` and `ProcessingActivity`. Specializes `MiningFeature`. Properties: `activityDuration`, `oreProcessed`, `producedWaste`, `producedMaterial`. |
| `ProcessingActivity` | Mine | A period of processing. Properties: `processingType` (`ProcessingActivityTypeValue`), `associatedPlant` → `ProcessingPlant` [1], `feedMaterial` → `MinedMaterial` [0..*], `feedProduct` → `Product` [0..*] (for example, alumina fed to an aluminium smelter). |
| `ProcessingPlant` | Mine | A plant that processes material from one or more mines. Specializes `MiningFeature`. Properties: `processingPlantName` [1..*], `status` (`ProcessingPlantStatusValue`) [1], `relatedActivity` → `ProcessingActivity` [0..*], `relatedMine` → `Mine` [1..*]. |
| `OreMeasureObservation` | MineralOccurrence | A dated estimate of ore, made under a stated classification method. Properties: `classificationMethod` (`ClassificationMethodValue`) [1], `date` [0..1], `sourceReference` [0..*], `oreAmount` → `OreMeasure` [1..*]. |

#### New data types
| Data type | Package | Description |
|---|---|---|
| `MineStatus` | Mine | One entry in a mine's status history: `status` (`MineStatusValue`), `startDate` [1], `endDate` [0..1]. |
| `ProcessingPlantName` | Mine | A plant name and whether it is the preferred name (`processingPlantName`, `isPreferred`). Works like `MineName`. |
| `WasteDimension` | Mine | Size of a mining waste deposit: `area`, `volume`, `density` (each `GSML_QuantityRange` [0..1]). |
| `ProductCommodityMeasure` | MineralOccurrence | The grade of one commodity in a product: `grade` (Quantity) [1] and `sourceCommodity` → `Commodity` [1]. |
| `TotalProduction` | MineralOccurrence | A new `OreMeasure` subtype for the cumulative past production of a mine. |

#### New properties on existing classes
| Class | Property | Type | Notes |
|---|---|---|---|
| `MiningFeature` | `sourceReference` | `CI_Citation` [0..*] | Moved up from `Mine`. |
| `MiningFeature` | `beginLifespanVersion`, `endLifespanVersion` | DateTime [0..1] | Moved up from `Mine`. |
| `Mine` | `relatedPlant` | → `ProcessingPlant` [0..*] | Plants that process ore from the mine. |
| `MiningActivity` | `miningType` | `MiningActivityTypeValue` [0..*] | Replaces 2.0's `activityType`. |
| `MiningWaste` | `miningWasteAmount` | `MiningWasteMeasure` [0..1] | Replaces 2.0's `wasteMeasure`. |
| `MiningWasteMeasure` | `miningWasteClassificationMethod` | `MiningWasteClassificationMethodValue` [1] | |
| `MiningWasteMeasure` | `date` | TM_Instant [0..1] | |
| `MiningWasteMeasure` | `sourceReference` | `CI_Citation` [0..*] | |
| `MiningWasteMeasure` | `waste` | Quantity [1] | |
| `MiningWasteMeasure` | `dimension` | `WasteDimension` [0..1] | Replaces 2.0's `density` and `volume`. |
| `MiningWasteMeasure` | `measureDetails` | `CommodityMeasure` [1..*] | Commodity amount, grade and cut-off, the same as for `OreMeasure`. |
| `MiningWasteMeasure` | `amountEstimationMethod` | `AmountEstimationMethodValue` [0..1] | |
| `MiningWasteMeasure` | `compositionEstimationMethod` | `CompositionEstimationMethodValue` [0..1] | |
| `MiningWasteMeasure` | `proposedExtractionMethod` | Category [0..1] | |
| `MineralOccurrence` | `oreEstimate` | `OreMeasureObservation` [0..*] | Replaces 2.0's `EarthResource.oreAmount`. |
| `Product` | `productMeasure` | `ProductCommodityMeasure` [0..*] | Replaces `Product.grade` and `Product.sourceCommodity`. |
| `Commodity` | `endUsePotential` | `EndUsePotentialValue` [0..*] | Moved from `MineralOccurrence.endusePotential`. |
| `EarthResourceDimension` | `depthOfCover` | `GSML_QuantityRange` [0..1] | Depth of cover for a resource that doesn't crop out. |
| `ExplorationActivity` | `sourceReference` | `CI_Citation` [0..*] | |

#### New code lists
These code lists type properties that are new in 3.0:

- `AmountEstimationMethodValue`, `CompositionEstimationMethodValue`, `MiningWasteClassificationMethodValue` (all for `MiningWasteMeasure`)
- `ProcessingPlantStatusValue` (for `ProcessingPlant.status`)
- `SupergeneProcessTypeValue` (for `SupergeneProcess.type`, which was a `swe:Category` in 2.0)

`MineStatusValue` (now used by `MineStatus.status`) and `ProcessingActivityTypeValue` (now used by `ProcessingActivity.processingType`) type properties that already existed in 2.0, so they are probably not new. The 2.0 schemas don't name code lists, so this needs checking against the 2.0 UML model.

---

### Changed

#### Renamed classes
| ERML 2.0 | ERML 3.0 |
|---|---|
| `SupergeneProcesses` | `SupergeneProcess` |
| `UNFClassification` | `UNFCClassification` |

#### Renamed properties
| Class | ERML 2.0 | ERML 3.0 |
|---|---|---|
| `MiningActivity` | `activityType` | `miningType` |
| `MinedMaterial` | `rawMaterialRole` (code list `RawMaterialRoleValue`) | `minedMaterialRole` (code list `MinedMaterialRoleValue`) |
| `MiningWaste` | `wasteMeasure` | `miningWasteAmount` |
| `MiningFeatureOccurrence` | `resolutionScale` (`gmd:MD_RepresentativeFraction`) | `resolutionRepresentativeFraction` (Integer) |
| `MineralOccurrence` → `Commodity` | `endusePotential` | `endUsePotential` (code list `EndUsePotentialValue`) |
| `OreMeasure` → `OreMeasureObservation` | `classificationMethodUsed` | `classificationMethod` |

#### Moved properties
| Property | ERML 2.0 location | ERML 3.0 location |
|---|---|---|
| `resourceExtraction`, `classification`, `supergeneModification`, `geneticDescription` | `EarthResource` | `MineralOccurrence` |
| `oreAmount` | `EarthResource` (→ `OreMeasure`) | Now `MineralOccurrence.oreEstimate` → `OreMeasureObservation`, whose `oreAmount` → `OreMeasure` |
| `endusePotential` | `MineralOccurrence` | `Commodity.endUsePotential` |
| `activityDuration`, `oreProcessed`, `producedWaste`, `producedMaterial` | `MiningActivity` | `Activity` (inherited by `MiningActivity` and `ProcessingActivity`) |
| `processingType` | `MiningActivity` | `ProcessingActivity` |
| `sourceReference`, `beginLifespanVersion`, `endLifespanVersion` | `Mine` | `MiningFeature` |
| `startDate`, `endDate` | `Mine` | `MineStatus` (one per status entry) |
| `date`, `sourceReference` | `OreMeasure` | `OreMeasureObservation` |
| `sourceCommodity` | `Product` [1..*] | `ProductCommodityMeasure` [1] |
| `grade` | `Product` | `ProductCommodityMeasure` |

#### Changed types
| Class.property | ERML 2.0 | ERML 3.0 |
|---|---|---|
| `Mine.status` | code list reference [1] | `MineStatus` [1..*] (dated history) |
| `MiningActivity` | specializes `MiningFeature` | specializes `Activity` |
| `MiningActivity.deposit` | → `EarthResource` | → `MineralOccurrence` |
| `MineralSystem.resultantResource` | → `EarthResource` | → `MineralOccurrence` |
| `CommodityMeasure.commodityAmount`, `cutOffGrade`, `grade` | `swe:QuantityRange` | `swe:Quantity` |
| `OreMeasure.ore` | `swe:QuantityRange` | `swe:Quantity` |
| `EarthResourceDimension.area`, `depth`, `length`, `width` | `swe:QuantityRange` [1..*] | `gsmlb:GSML_QuantityRange` [0..1] |
| `SupergeneProcess.type` | `swe:Category` | `SupergeneProcessTypeValue` code list |
| `MineralDepositModel` | GML object (`gml:AbstractGML`, has a `gml:id`) | Data type (`gml:AbstractObject`), embedded in `MineralOccurrence.classification` |
| `Product.production`, `recovery` | `swe:QuantityPropertyType` | inline `swe:Quantity` (same encoding as GeoSciML 4.1) |
| `MiningFeatureOccurrence.positionalAccuracy` | `swe:QuantityPropertyType` | inline `swe:Quantity` |
| All `sourceReference` properties | `gml:AbstractMetadataPropertyType` | `cit:CI_Citation_PropertyType` |

#### Cardinality changes
These properties were **required** in the 2.0 schema and are **optional** in 3.0:

| Class | Properties now optional |
|---|---|
| `Commodity` | `commodityImportance`, `commodityRank`, `source` [0..1] |
| `CommodityMeasure` | `commodityAmount`, `cutOffGrade`, `grade` [0..1] |
| `EarthResource` | `dimension`, `parent`, `beginLifespanVersion`, `endLifespanVersion` [0..1]; `explorationHistory`, `expression`, `form`, `shape`, `linearOrientation`, `planarOrientation`, `sourceReference`, `child` [0..*] |
| `EarthResourceDimension` | `area`, `depth`, `length`, `width` [0..1] (also no longer repeatable) |
| `EarthResourceMaterial` | `proportion` [0..1] |
| `Endowment` | `includesReserves`, `includesResources` [0..1] (no longer nillable) |
| `ExplorationActivity` | `explorationResult` [0..*] |
| `Mine` | `relatedMine`, `relatedActivity` [0..*] |
| `MinedMaterial` | `proportion` [0..1] |
| `MineralDepositModel` | `mineralDepositType` [0..*] |
| `MineralSystem` | `resultantResource` [0..*] |
| `MiningActivity` | `rawMaterial` [0..*] |
| `MiningFeatureOccurrence` | `observationMethod` [0..*], `positionalAccuracy` [0..1] |
| `MiningWaste` | `material`, `environmentalImpact`, `storageType` [0..*] |
| `OreMeasure` | `dimension`, `proposedExtractionMethod` [0..1] |
| `Product` | `production`, `recovery` [0..1]; `sourceReference` [0..*] |
| `Resource` | `includesReserves` [0..1] (no longer nillable) |
| `SupergeneProcess` | `material` [0..*], `depth` [0..1] |

Other cardinality changes:

- `CommodityMeasure.commodityOfInterest`: [1..*] → **[1]**. Each measure is now for exactly one commodity.
- `Mine.status`: [1] → **[1..*]**, as a dated `MineStatus` history.

#### Nil handling
- `ExplorationActivity.activityDuration`, `ExplorationActivity.explorationResult`, `MiningFeatureOccurrence.observationMethod`, `Mine.relatedActivity` and `MiningActivity.deposit` are now nillable («voidable»).
- `Endowment.includesReserves`, `Endowment.includesResources` and `Resource.includesReserves` are no longer nillable. They're optional instead.

---

### Removed

| Class | Property | Notes |
|---|---|---|
| `MiningActivity` | `activityType` | Replaced by `miningType`. Processing types move to `ProcessingActivity.processingType`. |
| `MineralDepositModel` | `mineralDepositGroup` | Removed. Deposit types are given by `mineralDepositType` only. |
| `MiningWasteMeasure` | `density`, `volume`, `grade` | Replaced by `dimension` (`WasteDimension`) and `measureDetails` (`CommodityMeasure`). |
| `Product` | `grade`, `sourceCommodity` | Replaced by `productMeasure` (`ProductCommodityMeasure`). |
| `OreMeasure` | `classificationMethodUsed`, `date`, `sourceReference` | Moved to `OreMeasureObservation`. |
| `Mine` | `startDate`, `endDate` | Moved to `MineStatus`. |

---

### Encoding

- **The 3.0 schemas are generated with ShapeChange 4.0** from `erml.qea`, using the configuration in `shapechange/erml-xsd.xml`. The encoding rule is `iso19136_2007_INSPIRE_Extensions`: the GML 3.3 rules plus nil reasons for «voidable» properties.
- **Element order** within each type follows the `sequenceNumber` tags in the model.
- **Data types** (`MinedMaterial`, `MineralDepositModel`, `SupergeneProcess`, `EarthResourceMaterial`, `ProductCommodityMeasure`, `MiningWasteMeasure` and others) are always encoded inline. They can't be referenced by `xlink:href`.
- **Model documentation** is carried into the XSDs as `xs:documentation` annotations. The 2.0 schemas had none.
