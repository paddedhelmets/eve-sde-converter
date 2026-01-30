### These tables are not processed which origin fuzzwork dumps have.

## Schema Updates Completed (2026-01-30)

### Critical Schema Fixes (Build 3031812+ compatibility)
- ✅ **dgmAttributeTypes** - Fixed `categoryID` → `attributeCategoryID`, added `attributeID` from `_key`, fixed `displayName` localization
- ✅ **dgmEffects** - Fixed `effectCategory` → `effectCategoryID`, added `effectID` from `_key`, fixed `displayName` localization

### Naming Corrections
- ✅ **charFactions** - Was listed as missing but is implemented as `chrFactions` (correct schema name)

---

## Remaining Unprocessed Tables

- agtResearchAgents ✅ **COMPLETED** (2026-01-29) - Implemented in processor.ts
- ~~charFactions~~ ✅ **ALREADY IMPLEMENTED** as `chrFactions`
- crpNPCCorporationDivisions
- crpNPCCorporationResearchFields
- crpNPCCorporationTrades
- crpNPCDivisions
- dgmExpressions
- industryActivity
- industryActivityMaterials
- industryActivityProbabilities
- industryActivityProducts
- industryActivityRaces
- industryActivitySkills
- invControlTowerResourcePurposes
- invFlags ✅ **COMPLETED** - Static data (hardcoded in schema.sql)
- invItems ❌ **OBSOLETE** - Removed from SDE (build 2960198), "Already available in other files"
- invNames ✅ **COMPLETED** - Custom processing (pulls from multiple files)
- invPositions ❌ **OBSOLETE** - Removed from SDE (build 2960198), "Part of 'map*' now"
- invTraits ❌ **OBSOLETE** - Moved to typeBonus.jsonl (build 2960198)
- invTypeReactions
- invUniqueNames ✅ **COMPLETED** - Custom processing (deduplicates names from certificates/types)
- invPositions ❌ **OBSOLETE** - Removed from SDE (build 2960198), "Part of 'map*' now"
- invTraits ❌ **OBSOLETE** - Moved to typeBonus.jsonl (build 2960198)
- invTypeReactions
- invVolumes
- mapCelestialGraphics
- mapCelestialStatistics
- mapConstellationJumps
- mapJumps
- mapLocationScenes
- mapLocationWormholeClasses
- mapRegionJumps
- mapSolarSystemJumps
- mapUniverse ❌ **OBSOLETE** - Removed from SDE (build 2960198), "Now available in 'map*'"
- ramActivities
- ramAssemblyLineStations
- ramAssemblyLineTypeDetailPerCategory
- ramAssemblyLineTypeDetailPerGroup
- ramAssemblyLineTypes
- ramInstallationTypeContents
- skins ✅ **COMPLETED** - Processed as `skinShip` table (expands skins.jsonl types array)
- staOperationServices
- staOperations
- staServices
- staStationTypes
- translationTables
- trnTranslationColumns
- trnTranslationLanguages
- warCombatZoneSystems
- warCombatZones