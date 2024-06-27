KMP supports tweaking UI in multiple ways directly through configuration of the App Settings. Below are the current App settings that affect Core UI are. 

* KMP.BannerLogo: image you can upload to app/webroot/img that you want to use in the upper left corner.
* KMP.EnablePublicRegistration: Enables or disables the ability for people to register themselves or not.
* KMP.Login.Graphic: The logo used on the login page (also pulled from app/webroot/img folder)
* KMP.LongSiteTitle: The site name used on the bottom left and where space is not an issue
* KMP.ShortSiteTitle: The site name used in the upper left along with in the title tag of each page
* Member.MobileCard.BgColor: background color of the mobile card
* Member.MobileCard.ThemeColor: Accent color used by the mobile card
* Member.ViewCard.Graphic: watermark graphic used on both member cards
* Member.ViewCard.HeaderColor: Accent color used at the top of the web member card

Plugins may have their own configurations to alter their UI. 

## Updating Member Card Layouts
There are a few out of the box areas where updates to the UI are as simple as editing a template and changing an App Setting. This is currently true for both of the member cards. 

To update the web member card do the following:
 1) copy app/templates/Members/view_card.php to a new name in the same folder
 2) make changes as you see fit
 3) update the App Setting "Member.ViewCard.Template"

To update the mobile member card do the following:
 1) copy app/templates/Members/view_mobile_card.php to a new name in the same folder
 2) make changes as you see fit
 3) update the App Setting "Member.ViewMobileCard.Template"