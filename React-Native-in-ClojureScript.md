## Table of Contents <sub><sup><sub>Created by [gh-md-toc](https://github.com/ekalinin/github-markdown-toc)</sub></sup><sub>

   * [Introduction](#introduction)
      * [My perspective](#my-perspective)
   * [The tooling hierarchy](#the-tooling-hierarchy)
   * [Platforms](#platforms)
      * [Hardware](#hardware)
         * [Android](#android)
         * [iOS](#ios)
      * [Software emulators/simulators](#software-emulatorssimulators)
         * [iOS](#ios-1)
         * [Android](#android-1)
            * [Android Studio](#android-studio)
            * [Genymotion](#genymotion)
   * [JavaScript tools](#javascript-tools)
   * [React](#react)
   * [React Native](#react-native)
      * [React Native libraries](#react-native-libraries)
   * [ClojureScript libraries and tools.](#clojurescript-libraries-and-tools)
   * [Resources and examples](#resources-and-examples)

# Introduction

Facebook's [React Native](https://facebook.github.io/react-native/) offers a powerful methodology for creating mobile applications. It combines the JavaScript ecosystem, access to most of the native APIs of Android and Apple's iOS, and a react framework that is well-suited for ClojureScript development.

Several fantastic libraries and tools have been written that make it straightforward to create React Native apps in ClojureScript. However, when I started down this path, I discovered that the documentation is still fragmented and the tool chains are still evolved. This article is a work in progress; an attempt to capture what I've learned so far.

It is almost, but not quite, a tutorial on how to setup a development environment for this. Since the ground is still shifting, and I'm still learning, this is just the next best thing -- a description of the tools and links to other documents that explain each area.

## My perspective

- My main computer is a Linux desktop, and my mobile devices are mostly Android.
- I code mostly in Clojure/ClojureScript and my current preferred ClojureScript tooling is re-frame. I've done a bit of pure JavaScript work recently, but not enough to be familiar with the constant growth of new and improved tools.
- I last touched Android development back in the stone ages of Android 1.5, nearly a decade ago.
- I am aware of earlier attempts to create Clojure/ClojureScript toolchains for Android and iOS, but I don't know enough about them to say anything useful.

I won't totally ignore the Mac/iOS side of things, or Om and other popular CLJS tools, but they won't be my focus. Mostly, I'll be looking at the tools I needed to learn in order to do a competent job of creating a re-frame ClojureScript React Native application in 2018.

Comments and corrections are invited. I would be thrilled to flesh out this article with more information.


# The tooling hierarchy

ClojureScript React Native development relies on a hierarchy of tools. Few developers are fluent users of all these tools. You don't require deep knowledge of most of them, but you do need to know what exists, how it can help you, and what bear-traps may catch you. To develop successfully, you will need some knowledge of the mobile platforms and development environments, of JavaScript tools, of React and React Native, of React Native libraries, and of ClojureScript libraries and tools. I'll discuss each of these below.

# Mobile platforms

## Hardware

### Android

[Android](https://www.android.com) is an open-source platform owned by Google. It powers most current mobile phones and tablets, including devices by Samsung, HTC, Huawei, OnePlus, Xaiomi, and [many others](https://www.appbrain.com/stats/top-manufacturers). 

Google releases new versions of Android roughly annually, with each version given a version number and a whimsical alphabetic name based on a snack food. The current version is 8.x (Oreo). Earlier versions remain [widely used](https://en.wikipedia.org/wiki/Android_version_history) for several years after release.

### iOS

iOS is Apple's mobile operating system for iPhones and iPads.

## Software emulators/simulators

Android development use emulators; iOS uses simulators. The difference is mostly just semantic, but there are some [key differences](https://stackoverflow.com/questions/4544588/difference-between-iphone-simulator-and-android-emulator). At the risk of offending some purists, I will mostly use the term emulator in this article.

When you are developing a CLJS React Native app, you can test on either the mobile hardware or on an emulator. For best accuracy, hardware testing is recommended, especially in final pre-release testing. On Android, indeed, you must test on multiple devices to ensure that your application will work for most users.

However, hardware development/testing is more cumbersome, and sometimes slower, than emulators. So, most of the time, you will first deploy to an emulator running on your development machine.

### iOS

The iOS simulator runs only on Apple computers. (I have seen rumors of techniques that allow some degree of emulation on Windows or Linux computers, but I don't know enough to say if this path is useful). It is probably impractical to develop for iOS on a Linux or Windows machine.

### Android

I know of two emulators for Android. Both run on all three significant development platforms (Windows, Mac, and Linux).

#### Android Studio

[Android Studio](https://developer.android.com/studio/index.html) is Google's official development tool. It bundles the Studio itself (an IDE built on IntelliJ), the SDKs for each Android version, and a set of Android emulators.

#### Genymotion

[Genymotion Desktop](https://www.genymotion.com) is a commercial replacement for Google's emulators. It is free [only](https://www.genymotion.com/pricing-and-licensing/) for personal use. I am currently using the free tier while I play and explore. I have not used Google's recent tools, so I don't know exactly what advantages are offered by Genymotion. They don't have a comparison sheet, but did direct me to these lists of [highlights](https://www.genymotion.com/desktop/) and [features](https://docs.genymotion.com/Content/03_Virtual_Devices/Virtual_Devices.htm).

It looks like Genymotion can be installed without first installing Android Studio. However, I installed Android Studio first. This required some minor fixups when I installed Expo (see below).

# JavaScript tools

## Node.js

[node.js](https://nodejs.org/) is a JavaScript runtime platform that runs directly on computers, rather than in a browser. It has evolved into a rich ecosystem with thousands of libraries and many development tools.

It is important for us as the platform that hosts most of the development tools we will need.

## npm

[npm](https://www.npmjs.com) is the primary package manager for node.js.

## Yarn

[Yarn](https://yarnpkg.com/en/) is a relatively new package manager and competitor to npm, which shares its backend of libraries. This early [article](https://code.facebook.com/posts/1840075619545360) explains the rationale for it.

Yarn is claimed to be superior to npm, but probably not in ways that really matter for the small-scale ways it will be used in my ClojureScript tool chain. The more important issue is that some relevant tutorials suggest using npm, while others use Yarn. As we bring together a set of disparate tools, just be aware that npm and yarn both do about the same thing, and may occasionally step on each other's toes.

_I'm handwaving here. I don't really understand the pros and cons of npm and yarn._

# React

[React](https://reactjs.org) is a JavaScript library for building user interface components. It is the base for React Native, and also for much current ClojureScript development. ClojureScript libraries [reagent](https://github.com/reagent-project/reagent), [re-frame](https://github.com/Day8/re-frame), [Om next](https://github.com/omcljs/om), [Rum](https://github.com/tonsky/rum), and others are all based on it. If you have not already drunk the React kool-aid, this article is probably not relevant for you.

# React Native

## Expo

[Expo](https://expo.io) is a free and open source toolchain built around React Native.

Expo augments React Native with support for systems devices such as the camera, contacts and local storage; UI components like icons and blur views; and services including asset management, push notification, and deployment.

I don't know if Expo will continue to do everything I need in the future, but it definitely eased my entry into CLJS React Native development.

### Expo resources

- Source: https://github.com/expo/expo
- Slack channel: https://expo-developers.slack.com

## React Native libraries

# ClojureScript libraries and tools.

Most ClojureScript developers of React Native applications start from one of two popular templates: Re-Natal or Expo-cljs-template.

## Re-Natal

[Re-Natal](https://github.com/drapanjanas/re-natal) is a command-line utility that automates setting up a CLJS React Native app with Reagent + re-frame, Om.Next or Rum.

Gadfly (Mathew Jaoudi) has written a brilliant [introduction to re-natal](https://gadfly361.github.io/gadfly-blog/posts-output/2016-11-13-clean-install-of-ubuntu-to-re-natal/), with step-by-step installation instructions for Ubuntu Linux. This guide is now more than a year old, and perhaps slightly dated.

## 

# Resources and examples
- [cljsrn slack channel](https://clojurians.slack.com/messages/C0E1SN0NM/)
- [cljsrn.org](http://cljsrn.org) is a compilation of resources for React Native in CLJS. Parts of are a bit dated, but the authors are doing a good job of keeping it up to date.

# Caveats

- VM does not work (at least with Gerymotion)

