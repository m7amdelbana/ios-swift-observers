# Swift Observers

The Observer design pattern in plain Swift, with a small generic `Observable` type and no dependencies.

![Swift](https://img.shields.io/badge/Swift-5-F05138) ![iOS](https://img.shields.io/badge/iOS-13.2%2B-000000) ![Pattern](https://img.shields.io/badge/Pattern-Observer-4285F4)

## The idea

- An **observable** holds a value and tells its observers when the value changes.
- An **observer** subscribes to those changes.

## Usage

```swift
let bobby = Children(age: 10)
let mommy = Parent()

bobby.age.addObserver(mommy) { newAge in
    print("Happy birthday! Now \(newAge)")
}

bobby.age.value = 11           // notifies mommy
bobby.age.removeObserver(mommy)
```

## Project structure

| File | Role |
| --- | --- |
| `Components/Observable.swift` | Wraps a value and notifies observers from `didSet` |
| `Components/ObserverProtocol.swift` | What an observer must provide, including an `id` |
| `Models/Children.swift` | Example model with observable properties |
| `Models/Parent.swift` | Example observer |

## Getting started

```bash
git clone https://github.com/m7amdelbana/ios-swift-observers.git
cd ios-swift-observers
open "swift-observers.xcodeproj"
```

Run the app and read the output in the Xcode console.

## Good to know

- Observers are stored by `id`, so give each one a unique value.
- Handlers are kept until they are removed. Capture `self` weakly in handlers owned by view controllers.
- For new projects, Combine and the Observation framework offer the same idea built in.

> Written in 2019 as a learning sample. Some APIs and dependencies have newer versions today.

## Author

**Mohamed Elbana** · [GitHub](https://github.com/m7amdelbana) · [LinkedIn](https://www.linkedin.com/in/mohamed-elbana-a5a214ab)

Questions and suggestions are welcome: please open an issue.
