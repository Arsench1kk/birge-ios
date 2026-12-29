# BIRGE · Shared commute planning in Almaty

BIRGE is a native iOS project and a bachelor's thesis in progress at Kazakh-British Technical University. The project explores how passengers and drivers can coordinate recurring trips and how a planner can assign requests within time and capacity limits.

## Start here

| Interest | Read the implementation | Check the evidence |
|---|---|---|
| Ride state in SwiftUI and TCA | [RideFeature](BIRGEPassenger/BIRGEPassenger/Features/Ride/RideFeature.swift) | [RideFeatureTests](BIRGEPassenger/BIRGEPassengerTests/RideFeatureTests.swift) |
| Real-time events | [WebSocketClient](BIRGEPassenger/BIRGECore/Sources/BIRGECore/WebSocket/WebSocketClient.swift) | [WebSocketClientTests](BIRGEPassenger/BIRGEPassengerTests/WebSocketClientTests.swift) |
| Demo behavior | [ProjectDemoFeature](BIRGEPassenger/BIRGEPassenger/Features/ProjectDemo/ProjectDemoFeature.swift) | [ProjectDemoFeatureTests](BIRGEPassenger/BIRGEPassengerTests/ProjectDemoFeatureTests.swift) |
| Scheduling | [Python solvers](https://github.com/Arsench1kk/birge-ios/tree/267af69cc6bbb712915353603bd2c564e75a58d9/matching-lab/src/matching_lab/solvers) | [Stage 5 report](https://github.com/Arsench1kk/birge-ios/blob/267af69cc6bbb712915353603bd2c564e75a58d9/matching-lab/docs/experiments/stage5/report.md) |

## Native workspace

The [Xcode project](BIRGEPassenger/BIRGEPassenger.xcodeproj) contains the [passenger app](BIRGEPassenger/BIRGEPassenger) and [BIRGEDrive](BIRGEPassenger/BIRGEDrive). The repository also includes [BIRGECore](BIRGEPassenger/BIRGECore) and a [Vapor backend](BIRGEPassenger/birge-vapor).

### Build configuration

| Component | What the checked-in files specify |
|---|---|
| [Xcode project](BIRGEPassenger/BIRGEPassenger.xcodeproj/project.pbxproj) | iOS deployment target 26.4 and Swift language mode 5.0 |
| [BIRGECore package](BIRGEPassenger/BIRGECore/Package.swift) | Swift tools 6.0 and iOS 17 as the package minimum |
| [iOS workflow](.github/workflows/ios.yml) | SwiftLint and a generic unsigned build of the BIRGEPassenger scheme on macOS 26 |

The package minimum applies to BIRGECore alone. Full app compatibility with iOS 17 and the minimum Xcode version have yet to be verified. The iOS workflow is configured to build the passenger app without running XCTest. See [Actions](https://github.com/Arsench1kk/birge-ios/actions) for individual check results.

## Research scope

The [matching lab](https://github.com/Arsench1kk/birge-ios/tree/267af69cc6bbb712915353603bd2c564e75a58d9/matching-lab) is on a separate research branch. Its experiments use synthetic requests. The linked Stage 5 report compares configurations with different solver versions, so it cannot isolate the contribution of a warm start. The mobile code on this branch and the research experiment have separate validation paths.

## Related work

[Architecture decisions](https://github.com/Arsench1kk/birge-architecture) · [Earlier UIKit prototype](https://github.com/Arsench1kk/BIRGE) · [Flutter course project](https://github.com/Arsench1kk/birge-commute-planner)
