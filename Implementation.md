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

SO: 7.03%

### ✔️ Capability - 9

### ✔️ DevX - 8

## Flutter

### ❓ Market Share - 5

Google's pet project seems to be doing pretty well for itself, 139k stars on its Github page, and it seems perfectly suited for Igor in terms of functionality. Its performances benchmarks seem fine, they certainly [blow React Native out of the water](https://medium.com/swlh/flutter-vs-native-vs-react-native-examining-performance-31338f081980), and while [macOS and Linux support is still in beta](https://github.com/flutter/flutter/wiki/Roadmap#desktop), it's at least made it that far. 

### ✔️ Capability - 7

Flutter is all written in Dart, and while Dart is pretty similar to Javascript, there's enough distinct elements that they can't really be considered the same. And unfortunately, Dart really only seems to be used for Flutter. For the Stack Overflow Developer survey, while [2/3 of respondents say they love working in Dart](https://insights.stackoverflow.com/survey/2021#section-most-loved-dreaded-and-wanted-programming-scripting-and-markup-languages), only [6% said they actually used the language](https://insights.stackoverflow.com/survey/2021#section-most-popular-technologies-programming-scripting-and-markup-languages). Weirdly enough, it's also the [worst paid language](https://insights.stackoverflow.com/survey/2021#section-top-paying-technologies-top-paying-technologies). I'm not developing Igor to make money, but it's not exactly an encouraging factor.

It seems like all of that practice in Dart won't really translate to other projects if Flutter's support drops (except at the highest level), and I also want to make Igor as accessible as possible to other developers, God knows I'll need all the help I can get.

### ✔️ DevX - 9

## .NET MAUI

(The artist formerly known as Xamarin)

### ✔️ Market Share - 9

### ❓ Capability - 6

### ✔️ DevX - 7

## Qt

### ✔️ Market Share - 7

### ❓ Capability - 5

### ❌ DevX - 2