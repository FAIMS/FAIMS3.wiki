# Overview
This page is created as a regression testing manual to identify any bugs in FAIMS3 app. The plan is to automate these tests starting in October 2022.
Before that, tests will be performed manually periodically. 

# Platforms supported
* On desktop (windows and Linux): 
1. Chrome
2. Safari
3. Firefox browsers.

* On iOS: iOS app. Browsers aren't supported.
* On Android: Android app. Browsers aren't supported.

# Browsers on mobile
Browsers on mobile devices aren't currently supported (although one day may be). 
Known problems on Android with Chrome are:
- "Take photos" camera defaults to selfie mode.
- "Take photos" camera is slow and results in poor quality images (duplicating of lines), that is worse with increased brightness.

# Devices used for testing
Android: Google pixel 4a (Android 12)
Windows 10: Chrome v98.
iOS: iPad 9th Generation. 
MacOS: MacBook Pro (?)

# Test scenarios

1. Test create new record (online).
2. Test create new record (offline).
3. Test edit existing record (online).
4. Test edit existing record (offline).
5. Concurrent editing (conflicts) - both online.
6. Concurrent editing - offline. 
7. Test delete records (online).
8. Test delete records (offline).
9. Test create new notebook.
10. Test edit notebook.
11. Test delete notebook.

