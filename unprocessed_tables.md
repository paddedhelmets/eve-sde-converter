### These tables are not processed which origin fuzzwork dumps have.

## Schema Updates Completed (2026-01-30)

### Critical Schema Fixes (Build 3031812+ compatibility)
- ✅ **dgmAttributeTypes** - Fixed `categoryID` → `attributeCategoryID`, added `attributeID` from `_key`, fixed `displayName` localization
- ✅ **dgmEffects** - Fixed `effectCategory` → `effectCategoryID`, added `effectID` from `_key`, fixed `displayName` localization

### New Table Implementations (2026-01-30)
- ✅ **crpNPCCorporationDivisions** - Processes npcCorporations.jsonl divisions array
- ✅ **crpNPCDivisions** - Processes npcCorporationDivisions.jsonl (divisionID, divisionName, description, leaderType)
- ✅ **industryActivity** - Processes blueprints.jsonl activities (typeID, activityID, time)
- ✅ **industryActivityMaterials** - Processes blueprints.jsonl materials arrays
- ✅ **industryActivityProducts** - Processes blueprints.jsonl products arrays
- ✅ **industryActivitySkills** - Processes blueprints.jsonl skills arrays
- ✅ **staOperationServices** - Junction table from stationOperations.jsonl services array
- ✅ **staOperations** - Processes stationOperations.jsonl with race-specific station type mappings
- ✅ **staServices** - Processes stationServices.jsonl (simple serviceID/serviceName mapping)
- ✅ **trnTranslationLanguages** - Processes translationLanguages.jsonl with numeric language ID mapping

### Naming Corrections
- ✅ **charFactions** - Was listed as missing but is implemented as `chrFactions` (correct schema name)

---

## Remaining Unprocessed Tables

- agtResearchAgents ✅ **COMPLETED** (2026-01-29) - Implemented in processor.ts
- ~~charFactions~~ ✅ **ALREADY IMPLEMENTED** as `chrFactions`
- ~~crpNPCCorporationDivisions~~ ✅ **COMPLETED** (2026-01-30) - Expands npcCorporations.jsonl divisions array
- crpNPCCorporationResearchFields
- crpNPCCorporationResearchFields
- crpNPCCorporationTrades
- ~~crpNPCDivisions~~ ✅ **COMPLETED** (2026-01-30) - Processes npcCorporationDivisions.jsonl
- dgmExpressions
- ~~industryActivity~~ ✅ **COMPLETED** (2026-01-30) - Custom processing for blueprints.jsonl
- ~~industryActivityMaterials~~ ✅ **COMPLETED** (2026-01-30) - Custom processing for blueprints.jsonl
- industryActivityProbabilities
- ~~industryActivityProducts~~ ✅ **COMPLETED** (2026-01-30) - Custom processing for blueprints.jsonl
- industryActivityRaces
- ~~industryActivitySkills~~ ✅ **COMPLETED** (2026-01-30) - Custom processing for blueprints.jsonl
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
- ~~staOperationServices~~ ✅ **COMPLETED** (2026-01-30) - Junction table from stationOperations.jsonl services
- ~~staOperations~~ ✅ **COMPLETED** (2026-01-30) - Processes stationOperations.jsonl
- ~~staServices~~ ✅ **COMPLETED** (2026-01-30) - Processes stationServices.jsonl
- staStationTypes
- translationTables
- trnTranslationColumns
- ~~trnTranslationLanguages~~ ✅ **COMPLETED** (2026-01-30) - Processes translationLanguages.jsonl
- warCombatZoneSystems
- warCombatZones