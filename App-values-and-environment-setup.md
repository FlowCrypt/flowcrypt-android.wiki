Values below. The App Name can be changed later, right? I will be re-naming CryptUp to FlowCrypt.

Later when it's published and ready, we can rename it to `FlowCrypt: Encrypt Gmail with PGP (formerly CryptUp)` or something like that.

1) App Name: `FlowCrypt`

2) package name	(com.flowcrypt.email)

3) app icon: for now let's use https://github.com/tomholub/cryptup-android-prototype/blob/master/design/logo/flowcrypt-256-256.png later we'll get another logo

4) min SDK version: I'm hoping to include API version 19 KitKat 4.4, as a big chunk of users are still on it. However, if there is a significant and useful functionality missing in v19, we can consider a newer version. For now, let's try to target v19. See https://en.wikipedia.org/wiki/Android_version_history#/media/File:Android_historical_version_distribution_-_vector.svg

5) max SDK version: Android 7.1/25

6) Support orientation: portrait only. We may add landscape a year later if enough people request it. For now, no need to worry about landscape.

7) For what dimensions design: We should be able to conveniently cover 90% of devices out there in terms of resolutions and aspect ratio. We should cover at least these two gropups:
 - Hi-Res design: 1920x1080
 - Low-res: 1280x720, 854x480, 800x480,960x540, 1024x600, 1280x800 (responsive)

That way we cover 90% based on http://hwstats.unity3d.com/mobile/display-android.html

For initial development, we can do only Hi-Res 1920x1080. Once basic functionality is done and we are happy with it, we can start working on the Low-res design. I think Low-res will be more work because it needs to be responsive to accommodate 6 slightly different screens, that's why starting with hi-res may make sense - just one resolution to worry about. Especially in the beginning where design may change based on early user feedback.

8) Do you plan to support the version for tablets? In the (distant) future. For now, it's fine if it just scales up the mobile design. No need for a special design yet.