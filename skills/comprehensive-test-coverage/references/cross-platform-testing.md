# Cross-Platform Testing Framework

## File Format Validation Testing

### NetMonitor .netmonblueprint Format

The NetMonitor iOS → macOS workflow depends on a specific file format. Here's how to test it comprehensively:

#### Blueprint Bundle Structure
```
scan-2024-01-15.netmonblueprint/
├── manifest.json          # Metadata and version info
├── floorplan.svg          # Vector floor plan  
├── rooms.json            # Room definitions and boundaries
├── measurements.json     # Optional: embedded measurements
└── assets/               # Additional files (images, etc.)
    └── thumbnail.png
```

#### Validation Test Pattern

```swift
@Test(.tags(.crossPlatform, .fileFormat))
func netmonBlueprintFormatValidation() async throws {
    let testBundle = "test-scan.netmonblueprint"
    let bundleURL = try loadTestBundle(testBundle)
    
    // 1. Validate bundle structure
    let validator = BlueprintBundleValidator()
    let structureResult = try validator.validateStructure(bundleURL)
    
    #require(structureResult.hasManifest, "Must have manifest.json")
    #require(structureResult.hasFloorPlan, "Must have floorplan.svg") 
    #require(structureResult.hasRooms, "Must have rooms.json")
    
    // 2. Validate manifest schema
    let manifest = try BlueprintManifest(bundleURL: bundleURL)
    #expect(manifest.version.isSupported, "Version must be supported")
    #expect(manifest.platform == .ios, "Source platform must be specified")
    #expect(manifest.exportDate != nil, "Export date must be present")
    
    // 3. Validate floor plan SVG
    let floorPlan = try SVGFloorPlan(bundleURL: bundleURL)
    #expect(floorPlan.hasValidDimensions, "SVG must have width/height")
    #expect(floorPlan.hasRoomPaths, "SVG must contain room boundary paths")
    #expect(floorPlan.units == .meters, "Units must be specified in SVG")
    
    // 4. Validate rooms data
    let rooms = try RoomsManifest(bundleURL: bundleURL)
    #expect(!rooms.rooms.isEmpty, "Must contain at least one room")
    
    for room in rooms.rooms {
        #expect(!room.name.isEmpty, "Room names must not be empty")
        #expect(room.bounds.area > 0, "Room bounds must have positive area")
        #expect(room.doorways.allSatisfy { $0.isValid }, "All doorways must be valid")
    }
    
    // 5. Cross-platform compatibility check
    let macValidator = MacOSBlueprintValidator()
    let compatResult = try await macValidator.validateCompatibility(bundleURL)
    
    #expect(compatResult.isImportable, "macOS must be able to import")
    #expect(compatResult.preservesRoomCount, "Room count must be preserved")
    #expect(compatResult.preservesDimensions, "Dimensions must be preserved")
}
```

#### Round-Trip Validation

```swift
@Test(.tags(.crossPlatform, .roundTrip))
func iOSExportMacOSImportRoundTrip() async throws {
    // 1. Create test scan data on iOS simulator
    let iOSSimulator = try await IOSSimulatorManager()
    let netmonApp = try await iOSSimulator.launchNetMonitor()
    
    // Use mock scan data for consistent testing
    let mockScan = TestDataGenerator.createMockRoomScan()
    let exportURL = try await netmonApp.exportScan(mockScan)
    
    // 2. Validate export was created correctly
    #require(FileManager.default.fileExists(atPath: exportURL.path))
    let exportSize = try exportURL.resourceValues(forKeys: [.fileSizeKey]).fileSize!
    #expect(exportSize > 1024, "Export must be substantial (>1KB)")
    
    // 3. Transfer to macOS (simulate realistic workflow)
    let macOSPath = try transferToMacOS(exportURL)
    
    // 4. Import on macOS
    let macSimulator = try await MacOSSimulatorManager()
    let macNetMon = try await macSimulator.launchNetMonitor()
    let importResult = try await macNetMon.importBlueprint(macOSPath)
    
    // 5. Validate data integrity
    #expect(importResult.rooms.count == mockScan.rooms.count)
    #expect(importResult.totalArea ≈ mockScan.totalArea, accuracy: 0.1)
    
    // 6. Generate heatmap to validate complete workflow
    let measurements = TestDataGenerator.sampleMeasurements()
    let heatmap = try await macNetMon.generateHeatmap(blueprint: importResult, 
                                                     measurements: measurements)
    
    #expect(!heatmap.dataPoints.isEmpty, "Heatmap must contain data")
    #expect(heatmap.colorScale.isValid, "Heatmap must have valid color scale")
}
```

### GrowWise CloudKit Data Synchronization

```swift
@Test(.tags(.crossPlatform, .cloudSync))
func growWiseCloudKitSyncValidation() async throws {
    // 1. Create test garden on device 1 (iPhone simulator)
    let iPhone = try await IOSSimulatorManager(device: .iPhone16Pro)
    let growWiseIPhone = try await iPhone.launchGrowWise()
    
    let testGarden = Garden(
        name: "Test Sync Garden",
        plants: [
            Plant(name: "Test Rose", variety: "Hybrid Tea", plantDate: Date()),
            Plant(name: "Test Tomato", variety: "Cherry", plantDate: Date())
        ]
    )
    
    let gardenID = try await growWiseIPhone.createGarden(testGarden)
    
    // 2. Force sync to CloudKit
    try await growWiseIPhone.triggerCloudKitSync()
    try await growWiseIPhone.waitForSyncCompletion(timeout: 30.0)
    
    // 3. Launch on device 2 (iPad simulator) 
    let iPad = try await IOSSimulatorManager(device: .iPadPro13)
    let growWiseiPad = try await iPad.launchGrowWise(iCloudAccount: sameAccount)
    
    // 4. Validate sync worked
    let syncedGardens = try await growWiseiPad.loadGardens()
    let syncedGarden = try #require(syncedGardens.first { $0.id == gardenID })
    
    #expect(syncedGarden.name == testGarden.name)
    #expect(syncedGarden.plants.count == testGarden.plants.count)
    
    // Validate plant details preserved
    let syncedRose = try #require(syncedGarden.plants.first { $0.name == "Test Rose" })
    #expect(syncedRose.variety == "Hybrid Tea")
    #expect(syncedRose.plantDate.timeIntervalSince1970 ≈ testGarden.plants[0].plantDate.timeIntervalSince1970, 
            accuracy: 1.0)
    
    // 5. Test conflict resolution
    // Update same garden on both devices
    try await growWiseIPhone.updateGarden(gardenID, name: "Updated from iPhone")
    try await growWiseiPad.updateGarden(gardenID, name: "Updated from iPad")
    
    // Both sync
    try await growWiseIPhone.triggerCloudKitSync()
    try await growWiseiPad.triggerCloudKitSync()
    
    // Wait for conflict resolution
    try await Task.sleep(for: .seconds(5))
    
    // Validate consistent state (last write wins)
    let finalIPhone = try await growWiseIPhone.loadGarden(gardenID)
    let finaliPad = try await growWiseiPad.loadGarden(gardenID)
    
    #expect(finalIPhone.name == finaliPad.name, "Conflict resolution must be consistent")
}
```

## Platform-Specific Testing Utilities

### iOS Simulator Management

```swift
class IOSSimulatorManager {
    let deviceName: String
    
    init(device: IOSDevice = .iPhone16Pro) {
        self.deviceName = device.simulatorName
    }
    
    func launchNetMonitor() async throws -> NetMonitorIOSApp {
        // Boot simulator
        try await Process.run("xcrun", "simctl", "boot", deviceName)
        try await Process.run("open", "-a", "Simulator")
        
        // Build and install
        let buildResult = try await buildNetMonitorIOS()
        try await Process.run("xcrun", "simctl", "install", "booted", buildResult.appPath)
        
        // Launch with console output
        try await Process.run("xcrun", "simctl", "launch", "--console", "booted", 
                             "com.blakemiller.netmonitor")
        
        return NetMonitorIOSApp(simulator: self)
    }
    
    func launchGrowWise(iCloudAccount: String? = nil) async throws -> GrowWiseIOSApp {
        // Setup iCloud account if specified
        if let account = iCloudAccount {
            try await setupiCloudAccount(account)
        }
        
        try await Process.run("xcrun", "simctl", "boot", deviceName)
        try await Process.run("open", "-a", "Simulator")
        
        let buildResult = try await buildGrowWise()
        try await Process.run("xcrun", "simctl", "install", "booted", buildResult.appPath)
        try await Process.run("xcrun", "simctl", "launch", "--console", "booted", 
                             "com.growwiser.app")
        
        return GrowWiseIOSApp(simulator: self)
    }
}
```

### macOS Application Testing

```swift
class MacOSSimulatorManager {
    func launchNetMonitor() async throws -> NetMonitorMacOSApp {
        let buildResult = try await buildNetMonitorMacOS()
        
        // Launch the app
        let appURL = buildResult.appURL
        try await Process.run("open", appURL.path)
        
        // Wait for launch
        try await Task.sleep(for: .seconds(2))
        
        return NetMonitorMacOSApp(appURL: appURL)
    }
}
```

### Cross-Platform File Transfer Simulation

```swift
struct FileTransferSimulator {
    static func simulateAirDrop(_ fileURL: URL) async throws -> URL {
        // Simulate realistic file transfer with potential data corruption
        let destinationURL = FileManager.default.temporaryDirectory
            .appendingPathComponent("transferred-\(UUID().uuidString)")
            .appendingPathComponent(fileURL.lastPathComponent)
        
        try FileManager.default.createDirectory(at: destinationURL.deletingLastPathComponent(),
                                              withIntermediateDirectories: true)
        
        // Copy with small delay to simulate transfer time
        try await Task.sleep(for: .milliseconds(100))
        try FileManager.default.copyItem(at: fileURL, to: destinationURL)
        
        return destinationURL
    }
    
    static func simulateCloudSync(_ data: Data, to service: CloudService) async throws -> Data {
        // Simulate cloud upload/download with potential modifications
        // (metadata additions, compression, etc.)
        
        switch service {
        case .iCloudDrive:
            // iCloud may add extended attributes
            return try await simulateiCloudProcessing(data)
        case .googleDrive:
            // Google Drive may modify timestamps
            return try await simulateGoogleDriveProcessing(data)
        }
    }
}
```

## Async Testing Patterns

### CloudKit Real Operations

```swift
@Test(.tags(.cloudKit, .integration))
func realCloudKitOperations() async throws {
    // Use real CloudKit container (test environment)
    let container = CKContainer(identifier: "iCloud.com.growwise.app.test")
    let database = container.privateCloudDatabase
    
    // Create test record
    let recordID = CKRecord.ID(recordName: "test-garden-\(UUID())")
    let record = CKRecord(recordType: "Garden", recordID: recordID)
    record["name"] = "Integration Test Garden"
    record["createdDate"] = Date()
    
    // Save to CloudKit
    let savedRecord = try await database.save(record)
    #expect(savedRecord.recordID == recordID)
    
    // Fetch from CloudKit
    let fetchedRecord = try await database.record(for: recordID)
    #expect(fetchedRecord["name"] as? String == "Integration Test Garden")
    
    // Update record
    fetchedRecord["name"] = "Updated Garden Name"
    let updatedRecord = try await database.save(fetchedRecord)
    
    // Verify update
    let refetchedRecord = try await database.record(for: recordID)
    #expect(refetchedRecord["name"] as? String == "Updated Garden Name")
    
    // Cleanup
    try await database.deleteRecord(withID: recordID)
    
    // Verify deletion
    do {
        _ = try await database.record(for: recordID)
        Issue.record("Record should have been deleted")
    } catch CKError.unknownItem {
        // Expected - record was deleted
    }
}
```

### Network Operations with Real Responses

```swift
@Test(.tags(.network, .integration))
func realNetworkOperations() async throws {
    // Test against real ping service with controlled expectations
    let service = WorldPingService()
    
    // Use reliable test target
    let results = try await service.ping(host: "1.1.1.1", maxHops: 3)
    
    // Validate realistic results
    #expect(!results.isEmpty, "Must return at least one result")
    
    let firstResult = results[0]
    #expect(firstResult.hop <= 3, "Hop count must be within max hops")
    #expect(firstResult.responseTime > 0, "Response time must be positive")
    #expect(firstResult.ipAddress.isValidIPv4, "Must return valid IP address")
    
    // Test error handling with invalid target
    let errorResults = try await service.ping(host: "invalid.nonexistent.domain", maxHops: 1)
    
    // Should handle gracefully, not crash
    #expect(errorResults.allSatisfy { $0.error != nil }, "Invalid host should return error results")
}
```

This framework ensures comprehensive testing of the actual user experience across platforms, not just isolated component functionality.