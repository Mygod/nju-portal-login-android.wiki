**UPDATE:** This feature has been removed. How billing works has changed. Now you will be charged within 10 seconds. And experiments show that using this feature tends to waste more money than not using it. And thus we decided to remove it. However you can still switch to old versions (2.1.2 and before) to try it out.

===

Reloginning is a **experimental** feature that is only available on version 1.3 and up. It is when the app logout, login again after 2s (due to poor implementation of the portal server), then wait for the specified time before repeating this procedure again. This feature is enabled only when the delay is >0 and you've logged in with this app so you will need to click `Login` after enabling this feature/installing a new version to enable this feature.

The following content is for `学生标准计时服务` only. If you are using another service, please [contribute by replying to this issue](https://github.com/Mygod/nju-portal-login-android/issues/6). Your help will be greatly appreciated. :smile:

## How billing works

When you've logged in, every 3min will cost 0.01RMB. The remainder will cost 0.01RMB as well if it's 30s or more. The first 30 hours are free and you won't be charged for more than 20RMB every month.

There are two possible methods to use relogin delay to utilize this.

## Unlimited free* network
By setting relogin delay to `~27000ms` (you may need to adjust this value by experimenting), you can reduce the fee to the minimum.

*However because of occasional Wi-Fi/portal connection losses (reason unknown), there is no guarantee that this feature will work all the time. But with the first 30 free hours, it's basically free.

Normally `27272ms` will do. If you found there are a lot of `00:00:30` `00:00:31` etc. in your log, try reducing the delay.

## Get more online time for showing off**
Since every 30s remained will be counted as 3min, you can **get a 6X SPEED BOOST for FREE** by setting relogin delay to `29000ms`-`30000ms`. I personally set it to `29876ms` just for fun.

**Showing off is bad, mkay? Don't show off, mmkay? You make people feel bad, mmmkay?

## Will this feature affect me using other apps?
Kind of, since when this feature is enabled, your network connection uptime is reduced to ~90%. It depends on what app you are using. If the app is optimized for poor network connections (which a good mobile app should've done) you will have no problem using it with this feature on.