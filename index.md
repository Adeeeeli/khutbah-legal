---
title: Qutbah, privacy policy
---

# Qutbah: privacy policy

Last updated 11 December 2026

## The short version

There is no account, no sign-up, no analytics, no advertising and no tracking. Nothing you record is stored on any server of ours.

Qutbah is not, however, fully offline, and we will not describe it that way. This section says exactly what leaves your phone, and when.

## Speech recognition

The Arabic is transcribed by a speech model built into the app. It runs entirely on your phone, and your audio is not sent anywhere.

If that model cannot run on your phone, the app uses Apple's speech recognition instead and asks your permission first. Where your device has Apple's Arabic model installed, that also happens on the device. Where it does not, iOS sends the audio to Apple's servers, where it is handled under Apple's privacy policy, not ours.

## Translation

A first translation is produced on your device by Apple's translation framework.

If you add your own API key or subscribe, AI translation is switched on. The transcribed Arabic text of a line, together with the previous line's English for context, is sent to an AI provider to be tidied and retranslated. Text only: your audio is never sent to that provider. Nothing identifying you is attached to the request, and we do not log it.

AI translation can be switched off in Settings. With it off, or with no key and no subscription, no text leaves the phone at all and translation is done by Apple's on-device translator.

If you subscribe, the request passes through our own relay, which checks that the subscription is active and hands the text on to the AI provider, Groq, without keeping it.

If you have entered your own API key, these requests go to your provider under your own account, and that provider's privacy policy governs them.

## Citations stay on the device

Quran and hadith detection is done entirely on your phone, against text bundled in the app. No part of recognising or citing a source involves a network request.

## What is stored, and where

Session transcripts and a diagnostic log are written to the app's own storage on your device so you can read a past session in History. They stay on the device, are included in your own device backups, and are deleted when you delete them in History or Diagnostics, or delete the app. They are never uploaded.

Your API key, if you supply one, is stored in the iOS keychain on this device only.

## Microphone

The microphone is used only while you are recording a session, and only for live translation. Audio is not written to a file and not kept after the line it produced has been transcribed.

## Children

Qutbah collects nothing about anyone, including children.

## Contact

Questions about this policy can be sent to the support address on the App Store listing.

[Terms of use](terms)
