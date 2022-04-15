I'm only one developer, with fairly limited time. If I have to try and maintain three different code bases-- for Android, iOS, and Desktop-- it's going to be so overwhelming that I'm just not going to get anything done. A cross-platform tool would make things much simpler, but the research I've done so far suggests that many cross platform options are dreadfully slow. 

Most of the statistics that I'm going to cite come from the [Stack Overflow 2021 Developer Survey](https://insights.stackoverflow.com/survey/2021) or [GitHut 2.0](https://madnight.github.io/githut/#/pull_requests/2021/4), and while that's by no means comprehensively representative of **ALL** developers in the world, those two sources constitute a **lot** of developers, so I think they're okay to use as a barometer 

# Factors to Consider

## Market Share/Potential for Collaboration

The popularity of a language/framework doesn't necessarily determine how "good" that framework is, but it _does_ indicate how likely I am to get help during the development process. People are more likely to contribute to an open source project if it relies on a framework with which they're already familiar, as opposed to having to learn a new framework before you can even make a pull request.

Additionally, if a framework/language is ubiquitous, then the skills that I cultivate while developing and maintaining Igor will be more transferable and applicable in other places (projects/jobs) than if that framework is niche.

## Capabilities

The chosen framework needs to be cross-platform, for Android/iOS and Windows/macOS/Linux. But apart from that capability, it should be _designed_ with cross-platform development in mind. The performance of the architecture and its suitability for UI design are also important.

## DevX

The framework should be enjoyable to work with and intuitive to implement, with guard rails in place to detect as many bugs as possible, as early in the process as possible. The license also shouldn't be too antagonistic; I'm considering using Patreon to help gain revenue for the development process, I don't want to use a license that's going to spring like a bear trap if someone donates to my open-source project.

# The Candidates

After doing a moderate amount of research, these were the options that seemed the most appealing:

## 💎 Rust + Flutter

For the time being, this is the choice I think I'll end up going with. Even though neither Flutter/Dart nor Rust is ubiquitous in the development space, their DevX seems fantastic. "Be the change you want to see in the world." If more projects are made in Flutter and/or Rust, then more developers will look into learning those frameworks, and they're more likely to receive corporate support in the future.

### ❓ Market Share - 6

While Flutter and Dart each have similarly low market share, the two of them combined is still more than flutter on its own.

#### Rust

Stack Overflow: 7.03%

GitHub: .7%

#### Flutter/Dart

Stack Overflow: 6.02%/13.55%

GitHub: .7%

### ✔️ Capability - 9

Flutter is designed to build UI's for all platforms, while Rust can already compile for those same platforms. Combining the two technologies leverages the strength of each, while allowing them to cover for each other's weakness.

### ✔️ DevX - 8

Rust is famously the most beloved language among its developers, and Dart isn't all that far behind. The only reason this has a lower score compared to Flutter-exclusive is because I've heard Rust has a pretty steep initial learning curve, and I'll have to manage tossing calls back and forth between the front and back ends with FFI's.

Rust: 86.98% Love

Dart: 63.77% Love

Flutter: 72.67% Love

## Tauri

I was reminded of this option in the middle of writing this wiki page. I'd initially dismissed it, because it seems primarily focused on desktop-exclusive development, and yet...

### ✔️ Market Share - 8

While Tauri's [moderate 36.6k GH stars](https://github.com/tauri-apps/tauri) don't earn it a mention on SO's Dev Survey, the front end is built in JavaScript and HTML, the most-known programming language by a **wide** margin. Whichever frontend framework I choose (likely React, depending on the license situation), everyone who knows that framework can help with Igor. That's a *lot* of extra helping hands.

### ❓ Capability - 6

While Tauri's performance cannot be denied, it's not yet ready for mobile, so throwing my hat in with this candidate would be a gamble. It also doesn't have the kind of corporate backing of Flutter or MAUI, so its future is less guaranteed. 

### ✔️ DevX - 7

While most developers know JavaScript, I think even its most avid fans would admit the language has its quirks, somewhat propped up by TypeScript and libraries like React. The only reason this scores 1 lower than Rust + Flutter is because Js seems slightly less enjoyable than Dart.

Rust: 86.98% Love

Javascript: 61.51% Love

React.js: 69.28% Love

## Flutter

### ❓ Market Share - 5

Flutter is all written in Dart, and while Dart is pretty similar to Javascript, there's enough distinct elements that they can't really be considered the same. And unfortunately, Dart really only seems to be used for Flutter. Weirdly enough, it's also the [worst paid language](https://insights.stackoverflow.com/survey/2021#section-top-paying-technologies-top-paying-technologies). I'm not developing Igor to make money, but it's not exactly an encouraging factor.

On the other hand, it has 139k stars on [its Github page](https://github.com/flutter/flutter), and it seems perfectly suited for Igor in terms of functionality.

### ✔️ Capability - 7

While [macOS and Linux support is still in beta](https://github.com/flutter/flutter/wiki/Roadmap#desktop), it's at least made it that far. Its performances benchmarks seem fine, they certainly [blow React Native out of the water](https://medium.com/swlh/flutter-vs-native-vs-react-native-examining-performance-31338f081980). However, its performance in terms of size and run-time probably doesn't compete super well with Rust integration, given the low-level control Rust can give the developer. Of course, the relevance of that fact varies *wildly*, depending on the application.

### ✔️ DevX - 9

A well-loved language and a well-loved framework, with the benefits of not needing to integrate two isolated runtime threads.

Dart: 63.77% Love

Flutter: 72.67% Love

## .NET MAUI

(The artist formerly known as Xamarin)

It's not yet known how enjoyable it is to work with Xamarin's successor. C#'s market share certainly dwarfs that of Rust or Dart, but the MAUI team [has stated](https://www.youtube.com/watch?v=Gkg046mYE3M) there are currently no plans to deploy to Linux.

## Qt

Most developers seem to dread working with the tools, for both Qt and C++, as well as Qt's license being pretty contagious. Despite C++'s market share, it's just not worth dealing with for new projects.