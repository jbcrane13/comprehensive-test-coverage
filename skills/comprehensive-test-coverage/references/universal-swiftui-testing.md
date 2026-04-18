# Universal SwiftUI Testing Framework

## Generic App Testing Base Classes

### Universal App Wrapper

```swift
protocol TestableSwiftUIApp {
    associatedtype AppType: App
    
    var bundleIdentifier: String { get }
    var appName: String { get }
    var supportedPlatforms: [Platform] { get }
    
    func launch(on platform: Platform) async throws -> Self
    func screenshot(_ identifier: String) async throws -> Screenshot
    func restart() async throws
    func forceQuit() async throws
    func navigateTo(_ destination: NavigationDestination) async throws
}

class GenericSwiftUIApp: TestableSwiftUIApp {
    let bundleIdentifier: String
    let appName: String
    let supportedPlatforms: [Platform]
    private let platform: Platform
    
    init(bundleIdentifier: String, appName: String, platforms: [Platform]) {
        self.bundleIdentifier = bundleIdentifier
        self.appName = appName
        self.supportedPlatforms = platforms
        self.platform = platforms.first ?? .iOS
    }
    
    func launch(on platform: Platform) async throws -> Self {
        switch platform {
        case .iOS:
            try await launchOnIOSSimulator()
        case .macOS:
            try await launchOnMacOS()
        }
        return self
    }
    
    private func launchOnIOSSimulator() async throws {
        let simulator = try IOSSimulatorManager()
        try await simulator.boot()
        try await simulator.install(bundleIdentifier: bundleIdentifier)
        try await simulator.launch(bundleIdentifier: bundleIdentifier)
    }
    
    private func launchOnMacOS() async throws {
        let process = Process()
        process.launchPath = "/usr/bin/open"
        process.arguments = ["-a", appName]
        try process.run()
        process.waitUntilExit()
    }
}
```

### Universal Data Model Testing

```swift
protocol TestableDataModel {
    associatedtype ModelType: PersistentModel
    
    static var testData: ModelType { get }
    static var invalidData: ModelType { get }
    
    func createTestModel() async throws -> ModelType
    func verifyPersistence(_ model: ModelType) async throws
    func verifyCloudKitSync(_ model: ModelType) async throws
}

extension TestableDataModel {
    func testDataPersistence() async throws {
        let model = try await createTestModel()
        
        // Force app restart to test persistence
        let app = try await GenericSwiftUIApp.current()
        try await app.forceQuit()
        try await app.launch(on: .iOS)
        
        // Verify data survived restart
        try await verifyPersistence(model)
    }
    
    func testCloudKitSync() async throws {
        let model = try await createTestModel()
        
        // Test across two simulated devices
        let device1 = try await GenericSwiftUIApp.launch(on: .iOS, device: "iPhone 16 Pro")
        let device2 = try await GenericSwiftUIApp.launch(on: .iOS, device: "iPad Pro", sameAppleID: true)
        
        // Verify sync worked
        try await verifyCloudKitSync(model)
    }
}
```

## Universal Testing Patterns

### SwiftData + CloudKit Pattern

```swift
@Test(.tags(.swiftData, .cloudKit))
func universalDataSyncPattern<T: TestableDataModel>(
    _ modelType: T.Type
) async throws {
    // 1. Create data on primary device
    let primaryApp = try await GenericSwiftUIApp.launch(on: .iOS)
    let model = try await modelType.createTestModel()
    
    // 2. Wait for CloudKit sync
    try await primaryApp.waitForSyncCompletion()
    
    // 3. Verify sync on secondary device
    let secondaryApp = try await GenericSwiftUIApp.launch(on: .iOS, 
                                                         device: .different, 
                                                         sameAppleID: true)
    
    let syncedModel = try await secondaryApp.findModel(id: model.id)
    try await modelType.verifyDataIntegrity(original: model, synced: syncedModel)
}
```

### Cross-Platform File Exchange Pattern

```swift
@Test(.tags(.crossPlatform))
func universalFileExchangePattern<T: ExportableData>(
    _ dataType: T.Type,
    from: Platform,
    to: Platform
) async throws {
    // 1. Create and export data on source platform
    let sourceApp = try await GenericSwiftUIApp.launch(on: from)
    let exportedData = try await sourceApp.exportData(type: dataType)
    
    // 2. Validate export format
    let validator = FileFormatValidator(for: dataType)
    try validator.validate(exportedData)
    
    // 3. Import on target platform
    let targetApp = try await GenericSwiftUIApp.launch(on: to)
    let importedData = try await targetApp.importData(exportedData, type: dataType)
    
    // 4. Verify data integrity
    try dataType.verifyIntegrity(exported: exportedData, imported: importedData)
}
```

### UI State Validation Pattern

```swift
@Test(.tags(.uiValidation))
func universalUIStatePattern<T: SwiftUIView>(
    _ viewType: T.Type
) async throws {
    let app = try await GenericSwiftUIApp.current()
    
    // 1. Navigate to target view
    try await app.navigateTo(viewType.navigationDestination)
    
    // 2. Capture initial state
    let initialState = try await app.screenshot("initial")
    
    // 3. Trigger state change through user action
    try await app.performUserAction(viewType.primaryAction)
    
    // 4. Verify UI updated correctly
    let updatedState = try await app.screenshot("updated")
    
    try await viewType.validateStateChange(
        from: initialState, 
        to: updatedState
    )
}
```

### Error State Recovery Pattern

```swift
@Test(.tags(.errorHandling))
func universalErrorRecoveryPattern<T: ErrorCondition>(
    _ errorType: T.Type
) async throws {
    let errorSimulator = ErrorSimulator()
    let app = try await GenericSwiftUIApp.launch(errorSimulator: errorSimulator)
    
    // 1. Trigger error condition
    try await errorSimulator.simulate(errorType)
    
    // 2. Perform action that will encounter error
    let errorScreen = try await app.performActionExpectingError(errorType.triggerAction)
    
    // 3. Validate error presentation
    try await errorType.validateErrorPresentation(errorScreen)
    
    // 4. Test recovery
    try await errorSimulator.resolve(errorType)
    try await errorScreen.performRecovery()
    
    // 5. Verify full functionality restored
    let recoveredState = try await app.validateFullFunctionality()
    #expect(recoveredState.isComplete)
}
```

## Project-Agnostic Test Categories

### 1. Core SwiftUI Patterns

```swift
// Navigation flow testing
@Test(.tags(.navigation))
func navigationFlowWorks() async throws {
    let app = try await GenericSwiftUIApp.current()
    
    // Test all major navigation paths
    let navPaths = app.discoverNavigationPaths()
    
    for path in navPaths {
        try await app.navigateToRoot()
        try await app.followNavigationPath(path)
        
        let destination = try await app.getCurrentDestination()
        #expect(destination == path.expectedDestination)
        
        // Test back navigation
        try await app.navigateBack(steps: path.depth)
        let backDestination = try await app.getCurrentDestination()
        #expect(backDestination == .root)
    }
}

// Form validation testing
@Test(.tags(.forms))
func formValidationWorks() async throws {
    let app = try await GenericSwiftUIApp.current()
    let forms = app.discoverForms()
    
    for form in forms {
        try await app.navigateTo(form.location)
        
        // Test invalid data
        try await app.fillForm(form, with: form.invalidTestData)
        let validationResult = try await app.attemptSubmit()
        #expect(!validationResult.succeeded, "Invalid data must be rejected")
        #expect(validationResult.showsErrorMessages, "Must show validation errors")
        
        // Test valid data  
        try await app.clearForm(form)
        try await app.fillForm(form, with: form.validTestData)
        let successResult = try await app.attemptSubmit()
        #expect(successResult.succeeded, "Valid data must be accepted")
    }
}
```

### 2. Data Layer Patterns

```swift
// SwiftData persistence testing
@Test(.tags(.swiftData))
func swiftDataPersistenceWorks() async throws {
    let modelTypes = app.discoverSwiftDataModels()
    
    for modelType in modelTypes {
        // Create test instance
        let testModel = try await modelType.createTestInstance()
        
        // Save through UI (not directly to model context)
        try await app.createModelThroughUI(testModel)
        
        // Force app restart
        try await app.forceQuit()
        try await app.launch(on: .iOS)
        
        // Verify persistence through UI
        let persistedModel = try await app.findModelThroughUI(testModel.id)
        try modelType.verifyEquivalence(testModel, persistedModel)
    }
}

// CloudKit sync testing
@Test(.tags(.cloudKit))
func cloudKitSyncWorks() async throws {
    guard app.usesCloudKit else { 
        throw XCTSkip("App doesn't use CloudKit")
    }
    
    // Test with real CloudKit test environment
    let container = CKContainer(identifier: app.cloudKitIdentifier)
    let database = container.privateCloudDatabase
    
    // Create data on device 1
    let device1 = try await app.launch(on: .iOS, device: .primary)
    let testModel = try await device1.createModelThroughUI()
    
    // Wait for sync
    try await device1.waitForSyncCompletion()
    
    // Verify on device 2
    let device2 = try await app.launch(on: .iOS, device: .secondary, sameAppleID: true)
    let syncedModel = try await device2.findModelThroughUI(testModel.id)
    
    #expect(syncedModel.isEquivalent(to: testModel))
}
```

### 3. Platform-Specific Patterns

```swift
// iOS-specific testing
@Test(.tags(.iOS))
func iOSSpecificFeatures() async throws {
    guard app.supportedPlatforms.contains(.iOS) else {
        throw XCTSkip("App doesn't support iOS")
    }
    
    let iOSApp = try await app.launch(on: .iOS)
    
    // Test iOS-specific features
    if app.supportsWidgets {
        try await testWidgetFunctionality(iOSApp)
    }
    
    if app.supportsShortcuts {
        try await testShortcutsIntegration(iOSApp)
    }
    
    if app.supportsSpotlight {
        try await testSpotlightIntegration(iOSApp)
    }
}

// macOS-specific testing
@Test(.tags(.macOS))
func macOSSpecificFeatures() async throws {
    guard app.supportedPlatforms.contains(.macOS) else {
        throw XCTSkip("App doesn't support macOS")
    }
    
    let macApp = try await app.launch(on: .macOS)
    
    // Test macOS-specific features
    if app.supportsMenuBar {
        try await testMenuBarIntegration(macApp)
    }
    
    if app.supportsFileImportExport {
        try await testFileOperations(macApp)
    }
}
```

## Configuration-Driven Testing

### Project Configuration

```swift
// ProjectTestConfig.swift
struct ProjectTestConfig {
    let appName: String
    let bundleIdentifier: String
    let supportedPlatforms: [Platform]
    let usesSwiftData: Bool
    let usesCloudKit: Bool
    let cloudKitIdentifier: String?
    
    // Define critical user workflows
    let criticalWorkflows: [UserWorkflow]
    
    // Define data models for testing
    let dataModels: [any TestableDataModel.Type]
    
    // Define cross-platform workflows
    let crossPlatformWorkflows: [CrossPlatformWorkflow]
}

// Example: NetMonitor configuration
let netMonitorConfig = ProjectTestConfig(
    appName: "NetMonitor",
    bundleIdentifier: "com.blakemiller.netmonitor",
    supportedPlatforms: [.iOS, .macOS],
    usesSwiftData: true,
    usesCloudKit: false,
    cloudKitIdentifier: nil,
    
    criticalWorkflows: [
        .networkScan,
        .worldPing,
        .roomScanExport // iOS only
    ],
    
    dataModels: [
        NetworkScanResult.self,
        RoomScan.self,
        PingResult.self
    ],
    
    crossPlatformWorkflows: [
        .roomScanIOSToMacOSHeatmap
    ]
)

// Example: GrowWise configuration  
let growWiseConfig = ProjectTestConfig(
    appName: "Cultivation",
    bundleIdentifier: "com.growwiser.app",
    supportedPlatforms: [.iOS],
    usesSwiftData: true,
    usesCloudKit: true,
    cloudKitIdentifier: "iCloud.com.growwise.app",
    
    criticalWorkflows: [
        .gardenCreation,
        .plantTracking,
        .gardenClubManagement
    ],
    
    dataModels: [
        Garden.self,
        Plant.self,
        GardenClub.self,
        GrowthRecord.self
    ],
    
    crossPlatformWorkflows: []
)
```

This framework allows any SwiftUI app to leverage the same comprehensive testing methodology while providing concrete examples from real projects.