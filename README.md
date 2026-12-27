# MemoryLeakTestKit

![Swift 6.0 compatible](https://img.shields.io/badge/Swift%20version-6.0-green.svg)
![Swift Package Manager](https://img.shields.io/badge/SPM-compatible-green.svg)
[![MIT license](https://img.shields.io/badge/lisence-MIT-yellow.svg)](https://github.com/Kuniwak/MemoryLeakTestKit/blob/master/LICENSE)

A testing library to detect memory leaks for Swift.

This library is under development.


## Supported Platforms

| Platform | Build Status |
|:---------|:-------------|
| Linux    | [![CircleCI](https://circleci.com/gh/Kuniwak/MemoryLeakTestKit/tree/master.svg?style=svg)](https://circleci.com/gh/Kuniwak/MemoryLeakTestKit/tree/master) |
| iOS      | [![Build Status](https://app.bitrise.io/app/457e68f44175b9c9/status.svg?token=AHKnQJD43MfDtDeh8-88Nw&branch=master)](https://app.bitrise.io/app/457e68f44175b9c9) |


## Installation

### Swift Package Manager

Add the package to the `dependencies` in your `Package.swift`:

```swift
.package(url: "https://github.com/Kuniwak/MemoryLeakTestKit.git", from: "0.0.2"),
```

Or in Xcode, select **File > Add Package Dependencies...** and enter the repository URL.


## Usage

```swift
import MemoryLeakTestKit


let memoryLeaks = detectLeaks {
    // Create a instance
    return target
}

XCTAssertTrue(
    memoryLeaks.leakedObjects.isEmpty,
    memoryLeaks.prettyDescription
)
```


## Example output

```
Summary:
    Found 2 leaked objects

Leaked objects:
    0:
        Description: Node
        Type: Node
        Location: (root).linkedNodes[0]
        Circular Paths: 
            self.linkedNodes[1] === self
    
    1:
        Description: Node
        Type: Node
        Location: (root)
        Circular Paths: 
            self.linkedNodes[0].linkedNodes[0] === self
```


# License

MIT
