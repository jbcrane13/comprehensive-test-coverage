# User Journey Testing Patterns

## NetMonitor Specific Patterns

### iOS Room Scan → macOS Heatmap Journey

```swift
@Test(.tags(.userJourney, .crossPlatform))
func completeRoomScanToHeatmapWorkflow() async throws {
    // 1. iOS: Create room scan
    let iOSApp = try await launchNetMonitorIOS()
    let scan = try await iOSApp.performRoomScan(timeout: 30.0)
    
    // 2. iOS: Export blueprint
    let exportURL = try await iOSApp.exportBlueprint(scan)
    
    // Validate export format
    let bundle = try BlueprintBundle(url: exportURL)
    #require(bundle.hasValidManifest, "Export must have valid manifest.json")
    #require(bundle.hasFloorPlanSVG, "Export must include floor plan SVG")
    
    // 3. Transfer to macOS (simulate user workflow)
    let sharedURL = try await simulateAirDropTransfer(exportURL)
    
    // 4. macOS: Import and validate
    let macOSApp = try await launchNetMonitorMacOS()
    let importedLayout = try await macOSApp.importBlueprint(sharedURL)
    
    #expect(importedLayout.rooms.count == scan.rooms.count)
    #expect(importedLayout.bounds.area > 0)
    
    // 5. macOS: Generate heatmap with real data
    let measurements = generateTestMeasurements(for: importedLayout)
    let heatmap = try await macOSApp.generateHeatmap(layout: importedLayout, 
                                                    measurements: measurements)
    
    // Validate heatmap is actually usable
    #expect(!heatmap.dataPoints.isEmpty, "Heatmap must contain measurement data")
    #expect(heatmap.hasColorGradient, "Heatmap must show visual gradient")
    #expect(heatmap.bounds.contains(measurements.first!.location), "Measurements must be within bounds")
}
```

### Light Mode Rendering Journey

```swift
@Test(.tags(.userJourney, .uiValidation))
func lightModeCompleteUserExperience() async throws {
    let verification = UIVerificationAgent()
    
    // 1. Launch in light mode
    let app = try await verification.launchNetMonitor(appearance: .light)
    
    // 2. Main screen validation
    let homeScreen = try await verification.screenshot("home-light")
    try await verification.validateLightModeContrast(homeScreen)
    try await verification.validateNoWhiteOnWhiteElements(homeScreen)
    
    // 3. Navigation workflow
    try await verification.navigateToWorldPing()
    let pingScreen = try await verification.screenshot("worldping-light")
    try await verification.validateLightModeContrast(pingScreen)
    
    // 4. Results display
    try await verification.startPing("google.com")
    let resultsScreen = try await verification.waitForResults(timeout: 10.0)
    try await verification.validateResultsReadableInLightMode(resultsScreen)
    
    // 5. Settings validation
    try await verification.navigateToSettings()
    let settingsScreen = try await verification.screenshot("settings-light")
    try await verification.validateAllControlsVisibleInLightMode(settingsScreen)
}
```

## GrowWise Specific Patterns

### Garden Club Creation for Older Users

```swift
@Test(.tags(.userJourney, .accessibility))
func gardenClubCreationSimplifiedWorkflow() async throws {
    let verification = UIVerificationAgent()
    
    // 1. Launch and validate home screen simplicity
    let app = try await verification.launchGrowWise()
    let homeScreen = try await verification.screenshot("home")
    
    // Validate for older users
    try await verification.validateMinimumButtonSize(homeScreen, size: 44.0)
    try await verification.validateMinimumTextSize(homeScreen, points: 17.0)
    try await verification.validateHighContrast(homeScreen, ratio: 7.0)
    
    // 2. Garden Club navigation (must be obvious)
    let gardenClubButton = try await verification.findLargestButton(homeScreen, 
                                                                   containing: "Garden Club")
    try await verification.tap(gardenClubButton.center)
    
    let clubScreen = try await verification.screenshot("club-list")
    try await verification.validateScreenNotOverwhelming(clubScreen, maxElements: 7)
    
    // 3. Club creation (simplified flow)
    try await verification.tapCreateClub()
    let createScreen = try await verification.screenshot("club-create")
    
    // Validate form is simple
    try await verification.validateMaxFormFields(createScreen, count: 3)
    try await verification.validateLargeInputFields(createScreen)
    
    // 4. Complete creation and validate success
    try await verification.createClub(name: "My Garden Club", 
                                    description: "A simple description")
    
    let successScreen = try await verification.waitForSuccess(timeout: 5.0)
    try await verification.validateObviousSuccessIndicator(successScreen)
}
```

### CloudKit Sync User Experience

```swift
@Test(.tags(.userJourney, .cloudSync))
func cloudKitSyncUserExperience() async throws {
    // 1. Create garden on device 1
    let device1 = try await launchGrowWise(simulatedDevice: .iPhone)
    let gardenID = try await device1.createGarden(name: "My Roses", 
                                                 plants: samplePlants)
    
    // 2. Trigger sync (simulate user action)
    try await device1.pullToRefresh()
    try await device1.waitForSyncCompletion(timeout: 30.0)
    
    // 3. Launch device 2 and validate sync worked
    let device2 = try await launchGrowWise(simulatedDevice: .iPad)
    let syncedGardens = try await device2.loadGardens()
    
    let syncedGarden = try #require(syncedGardens.first { $0.id == gardenID })
    #expect(syncedGarden.name == "My Roses")
    #expect(syncedGarden.plants.count == samplePlants.count)
    
    // 4. Test conflict resolution
    try await device1.updateGarden(gardenID, name: "My Red Roses")
    try await device2.updateGarden(gardenID, name: "My Beautiful Roses")
    
    // Both devices sync
    try await device1.waitForSyncCompletion(timeout: 30.0)
    try await device2.waitForSyncCompletion(timeout: 30.0)
    
    // Validate conflict was resolved (last write wins)
    let finalGarden1 = try await device1.loadGarden(gardenID)
    let finalGarden2 = try await device2.loadGarden(gardenID)
    #expect(finalGarden1.name == finalGarden2.name, "Conflict must resolve consistently")
}
```

## Cross-Platform File Format Validation

### NetMonitor Blueprint Compatibility

```swift
@Test("Blueprint format compatibility", arguments: [
    ("v2.1-ios-export.netmonblueprint", Platform.macOS(.monterey)),
    ("v2.1-ios-export.netmonblueprint", Platform.macOS(.ventura)),  
    ("v2.2-ios-export.netmonblueprint", Platform.macOS(.monterey)), // backwards compat
])
func blueprintCompatibilityMatrix(filename: String, platform: Platform) async throws {
    let testBundle = try loadTestBlueprint(filename)
    
    // Validate file structure
    #require(testBundle.hasManifest, "Blueprint must have manifest.json")
    #require(testBundle.hasSVGFloorPlan, "Blueprint must have floor plan")
    #require(testBundle.hasMetadata, "Blueprint must have room metadata")
    
    // Test import on target platform  
    let importer = BlueprintImporter(platform: platform)
    let result = try await importer.validateImport(testBundle)
    
    #expect(result.isValid, "Blueprint \(filename) must be valid on \(platform)")
    #expect(result.preservesRoomCount, "Room count must be preserved")
    #expect(result.preservesDimensions, "Dimensions must be preserved within 1% tolerance")
}
```

## Error State User Experience Validation

### Network Error Recovery

```swift
@Test(.tags(.errorHandling, .userExperience))
func networkErrorUserRecovery() async throws {
    let verification = UIVerificationAgent()
    
    // 1. Start in offline state
    let networkMock = NetworkSimulator(state: .offline)
    let app = try await verification.launchNetMonitor(network: networkMock)
    
    // 2. User attempts network operation
    try await verification.navigateToWorldPing()
    try await verification.startPing("google.com")
    
    // 3. Validate error is user-friendly
    let errorScreen = try await verification.waitForErrorState(timeout: 5.0)
    let errorScreenshot = try await verification.screenshot("network-error")
    
    try await verification.validateErrorIsUserFriendly(errorScreenshot)
    try await verification.validateHasRetryOption(errorScreenshot)
    try await verification.validateNoTechnicalJargon(errorScreenshot)
    
    // 4. Network recovers, user retries
    networkMock.state = .online
    try await verification.tapRetryButton()
    
    // 5. Validate recovery works
    let resultsScreen = try await verification.waitForResults(timeout: 15.0)
    try await verification.validateResultsArePresent(resultsScreen)
    try await verification.validateNoErrorIndicators(resultsScreen)
}
```

## Test Helpers and Utilities

### UIVerificationAgent Extensions

```swift
extension UIVerificationAgent {
    func validateForOlderUsers(_ screenshot: Screenshot) async throws {
        // Minimum accessibility standards for older demographic
        try await validateMinimumButtonSize(screenshot, size: 44.0)
        try await validateMinimumTextSize(screenshot, points: 17.0)
        try await validateHighContrast(screenshot, ratio: 7.0)
        try await validateMaxElementsPerScreen(screenshot, count: 7)
        try await validateNoOverlappingElements(screenshot)
        try await validateObviousNavigationCues(screenshot)
    }
    
    func validateCrossPlatformFileFormat(_ fileURL: URL, expectedFormat: FileFormat) async throws {
        let validator = FileFormatValidator(format: expectedFormat)
        let result = try await validator.validate(fileURL)
        
        #expect(result.isValid, "File format must be valid")
        #expect(result.isComplete, "File must contain all required components")
        #expect(result.isCompatible, "File must be compatible across platforms")
    }
}
```

### Test Data Generators

```swift
struct TestDataGenerator {
    static func sampleRoomScan() -> RoomScan {
        // Generate realistic room scan data for testing
        RoomScan(
            rooms: [
                Room(name: "Living Room", bounds: CGRect(x: 0, y: 0, width: 400, height: 300)),
                Room(name: "Kitchen", bounds: CGRect(x: 400, y: 0, width: 200, height: 300))
            ],
            walls: generateWalls(),
            dimensions: RoomDimensions(width: 600, height: 300, units: .feet)
        )
    }
    
    static func sampleNetworkMeasurements(for layout: RoomLayout) -> [NetworkMeasurement] {
        layout.rooms.flatMap { room in
            room.testPoints.map { point in
                NetworkMeasurement(
                    location: point,
                    timestamp: Date(),
                    signalStrength: Int.random(in: -80...(-30)),
                    downloadSpeed: Double.random(in: 10.0...100.0)
                )
            }
        }
    }
}
```

This pattern-based approach ensures every user journey is tested end-to-end with real data validation and screenshot verification.