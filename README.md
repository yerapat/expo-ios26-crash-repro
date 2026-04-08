# Expo SDK 55 — iOS 26 Crash Reproduction

Minimal reproduction for: **hermesvm crashes on iOS 26.3.1 — ObjCTurboModule NSException corrupts Hermes heap on startup**

## Environment

- Expo SDK: 55.0.11
- React Native: 0.83.4
- Device: iPhone 17 Pro Max (iPhone17,2)
- iOS: 26.3.1 (23D8133)
- hermesvm UUID (pre-built, unchanged across SDK 55 + SDK 56 canary): `b99b4f0d-1b56-3d94-940f-383f4f00c905`

## Steps to reproduce

1. Clone this repo
2. Install dependencies:
   ```bash
   npm install
   ```
3. Link to your EAS account and update `projectId` in `app.json`:
   ```bash
   eas init
   ```
4. Build for iOS internal distribution:
   ```bash
   eas build --platform ios --profile preview
   ```
5. Install the resulting `.ipa` on a device running **iOS 26.x** via TestFlight or direct install

## Expected behavior

App launches and displays "Hello from Expo SDK 55".

## Actual behavior

App crashes immediately on launch (within ~400ms) before rendering anything. Crash does not occur on iOS 18.x.

## Crash signature

```
Exception Type:  EXC_BAD_ACCESS (SIGSEGV)
Triggered by Thread: com.meta.react.turbomodulemanager.queue

Thread Crashed:
0  hermesvm   hermes::vm::DictPropertyMap::findOrAdd(...) + 184
1  hermesvm   hermes::vm::HiddenClass::addToPropertyMap(...) + 140
2  hermesvm   hermes::vm::HiddenClass::addProperty(...) + 824
3  hermesvm   hermes::vm::JSObject::addOwnPropertyImpl(...) + 124
4  hermesvm   hermes::vm::JSObject::addOwnProperty(...) + 448
5  hermesvm   hermes::vm::JSObject::putComputedWithReceiver_RJS(...) + 964
6  hermesvm   HermesRuntimeImpl::setPropertyValue(...) + 176
7  React      TurboModuleConvertUtils::convertNSExceptionToJSError(...) + 216
8  React      ObjCTurboModule::performVoidMethodInvocation(...) + 328
```

The `hermesvm.framework` UUID `b99b4f0d-1b56-3d94-940f-383f4f00c905` is **identical** in both SDK 55.0.11 and SDK 56 canary `20260402-87c5ce2`, indicating the pre-built Hermes binary has not been updated for iOS 26.
