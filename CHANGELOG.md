# Changelog

## 0.5.3

- Uses Android SDK 0.5.2: on a busy phone the security checks get time to
  finish, and stock system overlays are told apart from writable ones. iOS
  stays 0.4.2.
- Names the Android `private_profile` signal.

## 0.5.2

- Uses Android SDK 0.5.1: a slow first connection no longer sends a report
  without its hardware proof, which scored the device and withheld its visitor
  ID. iOS stays 0.4.2.

## 0.5.1

- Uses iOS SDK 0.4.2: a slow first connection no longer sends a report without
  its App Attest proof, which scored the device and withheld its visitor ID,
  and a system library is no longer counted as injected code on recent iOS
  versions. Android stays 0.5.0.

## 0.5.0

- Uses Android SDK 0.5.0: on a phone that passes hardware attestation, a
  reinstall keeps its visitor ID until a factory reset; see the Android SDK
  changelog. iOS stays 0.4.1.
