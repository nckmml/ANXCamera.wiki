# ANXCamera
by [AEonAX](https://github.com/XEonAX)

![ANXCamera](https://i.ibb.co/DWvD8Kz/68747470733a2f2f692e6962622e63.png)

## Changelogs
You can find all changelogs [here](https://github.com/nckmml/ANXCamera/wiki/ANXCamera-Changelogs).

## Downloads
* You can find ANXCamera [here](https://camera.aeonax.com/#predownloads). <br>
* You can find the add-ons [here](https://camera.aeonax.com/#addons). <br>
* You can find ANXCamera Pro [here](https://play.google.com/store/apps/details?id=com.aeonax.camerapro).

## How to install ANXCamera on Android R?
* Check if your device is listed in our updated wiki [here](https://github.com/nckmml/ANXCamera/wiki#devices-list), otherwise try to follow the steps below. <br>
* Make a backup of your data. <br>
* In case your phone is encrypted, momentarily remove your pin/password of the lockscreen, so the recovery didn't ask for it. <br>
**Note:** We suggest to follow this step because one user had a broken recovery and he complained with us that his recovery can't decrypt the password, so he was unable to remove anx camera modules and he had the only choice to format data because it's phone bootlooped. <br>
* Use any custom recovery that supports file manager like for eg. TWRP or OrangeFox recovery's, so in case you encounter any problem with our modules, you can easily remove them by follow the instructions that you can find [here](https://github.com/nckmml/ANXCamera/wiki#how-to-uninstall-anxcamera). <br>
**Note:** We strongly suggest you to don't use AOSP/LineageOS Recovery's because they are not user-friendly in case you need to remove our modules and you are not able to boot to system. <br>
* Download ANXCamera v185R by Noid from [here](https://camera.aeonax.com/#predownloads) and 48MPFIX v201 from [here](https://camera.aeonax.com/#addons). <br>
* Flash the downloaded archives in Magisk Manager. <br>
* Reboot and enjoy. <br>
* Install ANXCamera Pro from [here](https://play.google.com/store/apps/details?id=com.aeonax.camerapro).<br>
* If you have follow our steps for install ANXCamera and you have encountered a problem, check your [FAQ](https://github.com/nckmml/ANXCamera/wiki#faq) before asking any questions. <br>

## How to install ANXCamera on Android 10? 
* Check if your device is listed in our updated wiki [here](https://github.com/nckmml/ANXCamera/wiki#devices-list), otherwise try to follow the steps below. <br>
* Make a backup of your data. <br>
* In case your phone is encrypted, momentarily remove your pin/password of the lockscreen, so the recovery didn't ask for it. <br>
**Note:** We suggest to follow this step because one user had a broken recovery and he complained with us that his recovery can't decrypt the password, so he was unable to remove anx camera modules and he had the only choice to format data because it's phone bootlooped. <br>
* Use any custom recovery that supports file manager like for eg. TWRP or OrangeFox recovery's, so in case you encounter any problem with our modules, you can easily remove them by follow the instructions that you can find [here](https://github.com/nckmml/ANXCamera/wiki#how-to-uninstall-anxcamera). <br>
**Note:** We strongly suggest you to don't use AOSP/LineageOS Recovery's because they are not user-friendly in case you need to remove our modules and you are not able to boot to system. <br>
* Download latest ANXCamera from [here](https://camera.aeonax.com/#predownloads) , ANXFramework (if you're going to use ANXCamera v190) and 48MPFix (if your device has equal or more than 48MP back camera) or CustLibsQ (if your device has less than 48MP back camera)  from [here](https://camera.aeonax.com/#addons). <br>
* Flash the downloaded archives in Magisk Manager. <br>
* Reboot and enjoy. <br>
* Install ANXCamera Pro from [here](https://play.google.com/store/apps/details?id=com.aeonax.camerapro).<br>
* If you have follow our steps for install ANXCamera and you have encountered a problem, check your [FAQ](https://github.com/nckmml/ANXCamera/wiki#faq) before asking any questions. <br>

## How to uninstall ANXCamera?
* Uninstall ANXCamera and all add-ons from Magisk Manager. <br>
* Be sure to have follow our installation guide. <br>
* In case your phone for some reason bootloop, you can remove these folders with the recovery file manager: <br>
`/data/adb/modules/ANXFramework`
`/data/adb/modules/ANXCamera` <br>
`...` <br>

## FAQ
* **I am on Android 9, which version should I use?** <br>
Recommended version for Android Pie is v180. Might cause bootloop on rom update if not disabled before updating the rom.
* **I am getting black screen when I open ANXCamera.** <br>
Enable all permissions manually.
* **I am getting "Can't connect to camera" in Portrait mode.** <br>
Try 48MPFix or ANXCustlibs. If these don't fix it for you, it's likely that your rom / vendor is not fully compatible.
* **My front camera crash.**<br>
Try set Hand Gestures to False with ANXCamera Pro. You can find it [here](https://play.google.com/store/apps/details?id=com.aeonax.camerapro).
*  **ANXCamera support MIUI based rom?** <br>
No, although we are aware in some phones may works fine. **Note:** Don't submit any bug report/log if you are using a MIUI based rom because it will be ignored. <br>
* **How do I make it work on OxygenOS?**<br>
[Click here](https://github.com/nckmml/ANXCamera/wiki/OxygenOS) for more info about OxygenOS support.
* **ANXCamera support external microphone recording?** <br>
No, ask Xiaomi to implement this feature and you will get it. <br>
* **I have encountered a bootloop after have flash ANXCamera and ANXFramework.** <br>
Flash the add-on Bootloop Fix v190. You can find it [here](https://camera.aeonax.com/#addons).<br>
* **My rom use OSS custom vendor with AOSP Camera Provider. I have issues with portrait mode and wrong lenses.** <br>
Try flash the add-on ANXCameraProvider. You can find it [here](https://camera.aeonax.com/#addons).<br>
**Note:** This is an highly experimental add-on and it might not work for your phone. Try it at your own risk.
* **The brightness stuck at maximum after have flash ANXCamera and ANXFramework.** <br>
There's no fix for it yet. By the way this bug is FOD implementation related.
* **Why Google Photos show a low resolution when I take a 48mp photos or higher?** <br>
Google Photos can't handle dynamically changing files properly. The file is in fact full resolution, it's just showing wrong in Google Photos. Use a file manager for check the real resolution.
* **How do I fix mimoji2 not working?**<br>
Take a look at [this post](https://t.me/ANXMiuiCameraChat/349383).<br>
* **I have flash ANXCamera (or their add-ons) but the log shows me this error: "Magisk Manager isn't supported, flash in TWRP." What I can do?** <br>
Do a backup of your data (just in case something weird happens), dirty flash your current rom then flash ANXCamera and their add-ons via Magisk Manager.
* **ANXCamera support Android R?** <br>
Yes, ANXCamera v185R supports Android R.

## Devices list
Updated wiki's
* [begonia - A10](https://github.com/nckmml/ANXCamera/wiki/Redmi-Note-8-Pro-%23begonia)
* [beryllium - A10](https://github.com/nckmml/ANXCamera/wiki/Poco-F1-%23beryllium)
* [cepheus - A10](https://github.com/nckmml/ANXCamera/wiki/Mi-9-%23cepheus)
* [dipper - A10](https://github.com/nckmml/ANXCamera/wiki/Mi-8-%23dipper)
* [grus - A10](https://github.com/nckmml/ANXCamera/wiki/Mi-9-SE-%23grus)
* [lavender - A10](https://github.com/nckmml/ANXCamera/wiki/Redmi-Note-7-%23lavender)
* [onc/onclite - A10](https://github.com/nckmml/ANXCamera/wiki/Redmi-7-%23onc-%23onclite)
* [perseus - A10](https://github.com/nckmml/ANXCamera/wiki/Mi-Mix-3-%23perseus)
* [phoenix - A11](https://github.com/nckmml/ANXCamera/wiki/Redmi-K30-4G-%23phoenix)
* [polaris - A10](https://github.com/nckmml/ANXCamera/wiki/Mi-Mix-2S-%23polaris)
* [pyxis - A10](https://github.com/nckmml/ANXCamera/wiki/Mi-9-Lite-%23pyxis)
* [raphael - A10](https://github.com/nckmml/ANXCamera/wiki/Redmi-K20-Pro-&-Mi-9T-Pro-(raphael))
* [violet - A10](https://github.com/nckmml/ANXCamera/wiki/Redmi-Note-7-Pro-%23violet)

Outdated wiki's
* [davinci](https://github.com/nckmml/ANXCamera/wiki/Redmi-K20-&-Mi-9T-(davinci))
* [laurel_sprout](https://github.com/nckmml/ANXCamera/wiki/Mi-A3-(laurel_sprout))
* [sirius](https://github.com/nckmml/ANXCamera/wiki/Mi-8-SE-(Sirius))

No longer supported
* [whyred](https://github.com/nckmml/ANXCamera/wiki/Redmi-Note-5-(whyred))

# Pending test:

andromeda angelica apollo atom banana begonia bomb cannon cas cezanne cmi crux curtana dandelion davinci dipper draco equuleus excalibur galahad gauguin ginkgo gram hercules karna lancelot laurel_sprout laurus lmi merlin monet olive phoenix picasso pine raphael shiva sirius toco tucana umi ursa vangogh vela willow

## Community

Check our site [here](https://camera.aeonax.com/). <br>
Check our telegram group [here](https://t.me/ANXMiuiCameraChat). <br>
Check AEonAX Studios games for android [here](https://play.google.com/store/apps/dev?id=7080465608140581792). <br>
Check AEonAX Studios telegram group [here](https://t.me/ANXStudios). <br>