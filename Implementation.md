I'm only one developer, with fairly limited time. If I have to try and maintain three different code bases-- for Android, iOS, and Desktop-- it's going to be so overwhelming that I'm just not going to get anything done. A cross-platform tool would make things much simpler, but the research I've done so far suggests that many cross platform options are dreadfully slow. 

Most of the statistics that I'm going to cite come from the [Stack Overflow 2021 Developer Survey](https://insights.stackoverflow.com/survey/2021) or [GitHut 2.0]( and while that's by no means comprehensively representative of **ALL** developers in the world, . 

# The Candidates

After doing a moderate amount of research, these were the options the seemed the most appealing:

## Flutter

### Pros

Google's pet project seems to be doing pretty well for itself, 139k stars on its Github page, and it seems perfectly suited for Igor in terms of functionality. Its performances benchmarks seem fine, they certainly [blow React Native out of the water](https://medium.com/swlh/flutter-vs-native-vs-react-native-examining-performance-31338f081980), and while [macOS and Linux support is still in beta](https://github.com/flutter/flutter/wiki/Roadmap#desktop), it's at least made it that far. 

### Cons

Flutter is all written in Dart, and while Dart is pretty similar to Javascript, there's enough distinct elements that they can't really be considered the same. And unfortunately, Dart really only seems to be used for Flutter. For the Stack Overflow Developer survey, while [2/3 of respondents say they love working in Dart](https://insights.stackoverflow.com/survey/2021#section-most-loved-dreaded-and-wanted-programming-scripting-and-markup-languages), only [6% said they actually used the language](https://insights.stackoverflow.com/survey/2021#section-most-popular-technologies-programming-scripting-and-markup-languages). Weirdly enough, it's also the [worst paid language](https://insights.stackoverflow.com/survey/2021#section-top-paying-technologies-top-paying-technologies). I'm not developing Igor to make money, but it's not exactly an encouraging factor.

It seems like all of that practice in Dart won't really translate to other projects if Flutter's support drops (except at the highest level), and I also want to make Igor as accessible as possible to other developers, God knows I'll need all the help I can get.

## .NET MAUI

### Pros

C# has a pretty substantial marketshare, with 27.86% of respondents having experience

### Cons

## Qt

### Pros

### Cons

## Rust + Flutter

### Pros

### Cons