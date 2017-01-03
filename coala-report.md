# Initial findings
https://travis-ci.org/Angga-XII/WaniKani-for-Android/builds/188210566

generated .coafile: https://clbin.com/VLWNP

Status: Red

## File types

Which file extensions did you enable linting, and which bears were used?

| Ext.  | Bears used
| ----- | -----------
| .*    | FilenameBear, InvalidLinkBear, coalaBear
| .java | CheckstyleBear
| .html | HTMLLintBear, BootLintBear, LineLengthBear
| .xml  | XMLBear, LineLengthBear
| .md   | MarkdownBear, LineLengthBear
| .js   | JsComplexityBear, JSHintBear
| .yml  | LineLengthBear, YAMLLintBear

Which file types are not supported? none

Which file types had errors? Every file types mentioned above

## Errors
included here is just a portion of the errors
<pre>Executing section Default...

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/widget/adapter/NavigationSecondaryItemsAdapter.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/widget/adapter/navigation_secondary_items_adapter.java

[INFO][10:52:43] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/widget/adapter/NavigationSecondaryItemsAdapter.java' from 'FilenameBear'.

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/client/task/callback/CriticalItemsListGetTaskCallbacks.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/client/task/callback/critical_items_list_get_task_callbacks.java

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/app/fragment/card/AvailableCard.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/app/fragment/card/available_card.java

[INFO][10:52:43] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/client/task/callback/CriticalItemsListGetTaskCallbacks.java' from 'FilenameBear'.

[INFO][10:52:43] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/app/fragment/card/AvailableCard.java' from 'FilenameBear'.

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/layout/dialog_pref_screen_orientation.xml

|   2| <ScrollView•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/drawable/card_reviews_edittext_incorrect.xml

|   2| <layer-list•xmlns:android="http://schemas.android.com/apk/res/android">

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/client/task/StudyQueueGetTask.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/client/task/study_queue_get_task.java

[INFO][10:52:43] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/client/task/StudyQueueGetTask.java' from 'FilenameBear'.

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/layout/fragment_dashboard.xml

|   2| <LinearLayout•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/database/task/StudyQueueSaveTask.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/database/task/study_queue_save_task.java

[INFO][10:52:43] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/database/task/StudyQueueSaveTask.java' from 'FilenameBear'.

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/drawable/oval_disabled.xml

|   3| <shape•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/database/table/LevelProgressionTable.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/database/table/level_progression_table.java

[INFO][10:52:43] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/database/table/LevelProgressionTable.java' from 'FilenameBear'.

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/layout/item_radical_remaining.xml

|   3| <RelativeLayout•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/layout/dialog_legend.xml

|   3| ••••xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

WaniKani/res/layout/dialog_legend.xml

|   4| ••••xmlns:app="http://schemas.android.com/apk/res-auto"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res-auto

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/database/task/RecentUnlocksLoadTask.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/database/task/recent_unlocks_load_task.java

[INFO][10:52:43] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/database/task/RecentUnlocksLoadTask.java' from 'FilenameBear'.

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/layout/card_progress.xml

|   3| <LinearLayout•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/layout/header_simple.xml

|   3| <LinearLayout•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/client/task/CriticalItemsListGetTask.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/client/task/critical_items_list_get_task.java

[INFO][10:52:43] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/client/task/CriticalItemsListGetTask.java' from 'FilenameBear'.

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/models/Error.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/models/error.java

[INFO][10:52:43] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/models/Error.java' from 'FilenameBear'.

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/layout/dialog_open_source_licenses.xml

|   3| ••••xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/app/activity/NotificationDetailsActivity.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/app/activity/notification_details_activity.java

[INFO][10:52:43] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/app/activity/NotificationDetailsActivity.java' from 'FilenameBear'.

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/database/task/callback/CriticalItemsSaveTaskCallbacks.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/database/task/callback/critical_items_save_task_callbacks.java

[INFO][10:52:43] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/database/task/callback/CriticalItemsSaveTaskCallbacks.java' from 'FilenameBear'.

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/client/task/callback/StudyQueueGetTaskCallbacks.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/client/task/callback/study_queue_get_task_callbacks.java

[INFO][10:52:43] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/client/task/callback/StudyQueueGetTaskCallbacks.java' from 'FilenameBear'.

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/drawable/list_pressed_white.xml

|   3| <shape•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/layout/activity_main.xml

|   1| <android.support.v4.widget.DrawerLayout•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

WaniKani/res/layout/activity_main.xml

|   2| ••••xmlns:app="http://schemas.android.com/apk/res-auto"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res-auto

WaniKani/res/layout/activity_main.xml

|   3| ••••xmlns:tools="http://schemas.android.com/tools"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/tools

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/layout/activity_browser.xml

|   3| <LinearLayout•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/anim/fade_in.xml

|   3| <alpha•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/drawable/selector_background_white.xml

|   3| <selector•xmlns:android="http://schemas.android.com/apk/res/android"•android:enterFadeDuration="@android:integer/config_shortAnimTime"•android:exitFadeDuration="@android:integer/config_mediumAnimTime">

|    | [MAJOR] InvalidLinkBear:

|    | 

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

Broken link - unable to connect to http://schemas.android.com/apk/res/android

WaniKani/res/layout/dialog_pref_recent_unlocks_number.xml

|   2| <ScrollView•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/content/notification/NotificationReceiver.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/content/notification/notification_receiver.java

[INFO][10:52:43] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/content/notification/NotificationReceiver.java' from 'FilenameBear'.

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/models/WaniKaniItem.java

[INFO][10:52:43] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/models/WaniKaniItem.java' from 'FilenameBear'.

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

|    |++++| b/WaniKani/src/tr/xip/wanikani/models/wani_kani_item.java

WaniKani/res/layout/card_reviews.xml

|   3| <LinearLayout•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | [WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

Broken link - unable to connect to http://schemas.android.com/apk/res/android

WaniKani/res/layout/fragment_profile.xml

|   2| <RelativeLayout•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

WaniKani/res/layout/fragment_profile.xml

|   3| ••••xmlns:tools="http://schemas.android.com/tools"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/tools

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/models/UnlockItem.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/models/unlock_item.java

[INFO][10:52:43] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/models/UnlockItem.java' from 'FilenameBear'.

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/drawable/radical_progress_horizontal_holo_light.xml

|  17| <layer-list•xmlns:android="http://schemas.android.com/apk/res/android">

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/drawable/gradient_actionbar.xml

|   3| <shape•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/client/task/SRSDistributionGetTask.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/client/task/s_r_s_distribution_get_task.java

[INFO][10:52:43] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/client/task/SRSDistributionGetTask.java' from 'FilenameBear'.

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/models/CriticalItem.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/models/critical_item.java

[INFO][10:52:43] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/models/CriticalItem.java' from 'FilenameBear'.

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/client/WaniKaniApi.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/client/wani_kani_api.java

[INFO][10:52:43] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/client/WaniKaniApi.java' from 'FilenameBear'.

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/src/tr/xip/wanikani/client/WaniKaniApi.java

|  22| ••••private•static•final•String•API_HOST•=•"https://www.wanikani.com/api/user";

|    | [NORMAL] InvalidLinkBear:

|    | Broken link - unable to connect to https://www.wanikani.com/api/user (HTTP Error: 404)

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/drawable/progress_horizontal_apptheme.xml

|  20| <layer-list•xmlns:android="http://schemas.android.com/apk/res/android">

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/userscripts/WaniKaniKunOn.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/userscripts/wani_kani_kun_on.java

[INFO][10:52:43] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/userscripts/WaniKaniKunOn.java' from 'FilenameBear'.

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/drawable/oval_apptheme_main_dark.xml

|   3| <shape•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/drawable-v21/selector_background_neutral_grid_item.xml

|   3| <ripple•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/app/fragment/ProfileFragment.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/app/fragment/profile_fragment.java

[INFO][10:52:43] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/app/fragment/ProfileFragment.java' from 'FilenameBear'.

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/client/task/callback/UserInfoGetTaskCallbacks.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/client/task/callback/user_info_get_task_callbacks.java

[INFO][10:52:43] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/client/task/callback/UserInfoGetTaskCallbacks.java' from 'FilenameBear'.

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/userscripts/IgnoreButton.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/userscripts/ignore_button.java

[INFO][10:52:43] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/userscripts/IgnoreButton.java' from 'FilenameBear'.

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/layout/card_critical_items.xml

|   3| <LinearLayout•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/userscripts/WaniKaniImprove.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/userscripts/wani_kani_improve.java

[INFO][10:52:43] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/userscripts/WaniKaniImprove.java' from 'FilenameBear'.

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/layout/activity_item_details.xml

|   3| <FrameLayout•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

WaniKani/res/layout/activity_item_details.xml

|   4| ••••xmlns:app="http://schemas.android.com/apk/res-auto"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res-auto

WaniKani/res/layout/activity_item_details.xml

|   9| ••••<tr.xip.wanikani.widget.ObservableScrollView•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

WaniKani/res/layout/activity_item_details.xml

|  10| ••••••••xmlns:app="http://schemas.android.com/apk/res-auto"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res-auto

WaniKani/res/layout/activity_item_details.xml

|  11| ••••••••xmlns:tools="http://schemas.android.com/tools"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/tools

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/drawable-v21/selector_background_oval.xml

|   3| <ripple•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/client/task/RecentUnlocksListGetTask.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/client/task/recent_unlocks_list_get_task.java

[INFO][10:52:43] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/client/task/RecentUnlocksListGetTask.java' from 'FilenameBear'.

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/layout/item_vocabulary.xml

|   2| <FrameLayout•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/app/fragment/card/ProgressCard.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/app/fragment/card/progress_card.java

[INFO][10:52:43] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/app/fragment/card/ProgressCard.java' from 'FilenameBear'.

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/drawable/oval_burned.xml

|   3| <shape•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/layout/item_critical_grid.xml

|   2| <FrameLayout•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/JapaneseIME.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/japanese_i_m_e.java

[INFO][10:52:43] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/JapaneseIME.java' from 'FilenameBear'.

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/app/activity/Browser.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/app/activity/browser.java

[INFO][10:52:43] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/app/activity/Browser.java' from 'FilenameBear'.

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/preference/custom/CriticalItemsNumberPreference.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/preference/custom/critical_items_number_preference.java

[INFO][10:52:43] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/preference/custom/CriticalItemsNumberPreference.java' from 'FilenameBear'.

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/layout/activity_notification_details.xml

|   2| <ScrollView•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

WaniKani/res/layout/activity_notification_details.xml

|   3| ••••xmlns:tools="http://schemas.android.com/tools"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/tools

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/drawable/divider_48dp_left.xml

|   3| <inset•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/database/task/callback/StudyQueueSaveTaskCallbacks.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/database/task/callback/study_queue_save_task_callbacks.java

[INFO][10:52:43] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/database/task/callback/StudyQueueSaveTaskCallbacks.java' from 'FilenameBear'.

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/layout/item_radical.xml

|   2| <FrameLayout•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/managers/PrefManager.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/managers/pref_manager.java

[INFO][10:52:43] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/managers/PrefManager.java' from 'FilenameBear'.

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/ExternalFramePlacer.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/external_frame_placer.java

[INFO][10:52:43] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/ExternalFramePlacer.java' from 'FilenameBear'.

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/menu/menu_radicals.xml

|   2| <menu•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

WaniKani/res/menu/menu_radicals.xml

|   3| ••••xmlns:app="http://schemas.android.com/apk/res-auto">

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res-auto

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/app/activity/CriticalItemsActivity.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/app/activity/critical_items_activity.java

[INFO][10:52:43] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/app/activity/CriticalItemsActivity.java' from 'FilenameBear'.

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/database/task/callback/CriticalItemsLoadTaskCallbacks.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/database/task/callback/critical_items_load_task_callbacks.java

[INFO][10:52:43] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/database/task/callback/CriticalItemsLoadTaskCallbacks.java' from 'FilenameBear'.

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/drawable-v21/selector_background.xml

|   3| <ripple•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/dialogs/LevelPickerDialogFragment.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/dialogs/level_picker_dialog_fragment.java

[INFO][10:52:43] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/dialogs/LevelPickerDialogFragment.java' from 'FilenameBear'.

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/drawable/list_pressed.xml

|   3| <shape•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/layout/fragment_navigation_drawer.xml

|   1| <LinearLayout•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

WaniKani/res/layout/fragment_navigation_drawer.xml

|   2| ••••xmlns:tools="http://schemas.android.com/tools"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/tools

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/layout/lastitem.xml

|   2| <LinearLayout•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/widget/adapter/RecentUnlocksArrayAdapter.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/widget/adapter/recent_unlocks_array_adapter.java

[INFO][10:52:43] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/widget/adapter/RecentUnlocksArrayAdapter.java' from 'FilenameBear'.

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/drawable/divider.xml

|   2| <shape•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/layout/activity_settings.xml

|   2| <LinearLayout•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

WaniKani/res/layout/activity_settings.xml

|  12| ••••••••<ScrollView•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/drawable/pattern_diagonal_xml.xml

|   2| <bitmap•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/drawable/list_focused.xml

|   3| <shape•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/database/DatabaseManager.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/database/database_manager.java

[INFO][10:52:43] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/database/DatabaseManager.java' from 'FilenameBear'.

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/anim/fade_controller.xml

|   3| <layoutAnimation•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/NativeKeyboard.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/native_keyboard.java

[INFO][10:52:43] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/NativeKeyboard.java' from 'FilenameBear'.

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

[WARNING][10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/layout/activity_web_view.xml

|   2| <LinearLayout•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

WaniKani/res/layout/activity_web_view.xml

|   3| ••••xmlns:tools="http://schemas.android.com/tools"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/tools

[WARNING]

WaniKani/res/layout/dialog_pref_critical_items_percentage.xml

|   2| <ScrollView•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | [10:52:43] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

[WARNING]Broken link - unable to connect to http://schemas.android.com/apk/res/android</pre>