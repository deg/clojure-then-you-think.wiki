# React Native tools

How to create mobile apps in ClojureScript.

## Introduction

Facebook's [React Native](https://facebook.github.io/react-native/) offers a powerful methodology for creating mobile applications. It combines the JavaScript ecosystem, access to most of the native APIs of Android and Apple's iOS, and a react framework that is well-suited for ClojureScript development.

Several fantastic libraries and tools have been written that make it straightforward to create React Native apps in ClojureScript. However, when I started down this path, I discovered that the documentation is still fragmented and the tool chains are still evolved. This article is a work in progress; an attempt to capture what I've learned so far.

### My perspective

- My main computer is a Linux desktop, and my mobile devices are mostly Android. I won't totally ignore the Mac/iOS side of things, but they won't be my focus. (I will happily accept extensions and corrections to this article that address that important space).

- Before React Native, there had been several other attempts to create Clojure/ClojureScript toolchains for Android and iOS. I don't know enough about them. My perspective will be React Native, from a perspective of early 2018.

## The tooling hierarchy

ClojureScript React Native development relies on a hierarchy of tools. Few developers are fluent users of all these tools. You don't require deep knowledge of most of them, but you do need to know what exists, how it can help you, and what bear-traps may catch you. To develop successfully, you will need some knowledge of the mobile platforms and development environments, of JavaScript tools, of React and React Native, of React Native libraries, and of ClojureScript libraries and tools.

## Platforms

### Hardware

#### Android

[Android](https://www.android.com) is an open-source platform owned by Google. It powers most current mobile phones and tablets, including devices by Samsung, HTC, Huawei, OnePlus, Xaiomi, and [many others](https://www.appbrain.com/stats/top-manufacturers). 

Google releases new versions of Android roughly annually, with each version given a version number and a whimsical alphabetic name based on a snack food. The current version is 8.x (Oreo). Earlier versions remain [widely used](https://en.wikipedia.org/wiki/Android_version_history) for several years after release.

#### iOS

iOS is Apple's mobile operating system for iPhones and iPads.

### Software emulators/simulators

Android development use emulators; iOS uses simulators. The difference is mostly just semantic, but there are some [key differences](https://stackoverflow.com/questions/4544588/difference-between-iphone-simulator-and-android-emulator).

#### iOS

#### Android

## Resources

