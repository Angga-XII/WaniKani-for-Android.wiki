# Initial findings
https://travis-ci.org/Angga-XII/WaniKani-for-Android/builds/187890289

generated .coafile: https://clbin.com/53p3g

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
<pre>|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/database/task/UserSaveTask.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/database/task/user_save_task.java

[INFO][13:06:17] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/database/task/UserSaveTask.java' from 'FilenameBear'.

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/content/notification/NotificationPublisher.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/content/notification/notification_publisher.java

[INFO][13:06:17] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/content/notification/NotificationPublisher.java' from 'FilenameBear'.

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/client/task/callback/KanjiListGetTaskCallbacks.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/client/task/callback/kanji_list_get_task_callbacks.java

[INFO][13:06:17] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/client/task/callback/KanjiListGetTaskCallbacks.java' from 'FilenameBear'.

[WARNING][13:06:17] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/drawable/radical_progress_indeterminate_horizontal_holo_light.xml

|  20| ••••••••xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/NativeKeyboard.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/native_keyboard.java

[INFO][13:06:17] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/NativeKeyboard.java' from 'FilenameBear'.

[WARNING][13:06:17] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/layout/card_reviews.xml

|   3| <LinearLayout•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/userscripts/WaniKaniImprove.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/userscripts/wani_kani_improve.java

[INFO][13:06:17] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/userscripts/WaniKaniImprove.java' from 'FilenameBear'.

[WARNING][13:06:17] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/AndroidManifest.xml

|    |++++| b/WaniKani/android_manifest.xml

[INFO][13:06:17] Applied 'ShowPatchAction' on 'WaniKani/AndroidManifest.xml' from 'FilenameBear'.

WaniKani/AndroidManifest.xml

|   2| <manifest•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/client/task/StudyQueueGetTask.java

[INFO][13:06:17] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/client/task/StudyQueueGetTask.java' from 'FilenameBear'.

[WARNING][13:06:17] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

[WARNING][13:06:17] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.|    |++++| b/WaniKani/src/tr/xip/wanikani/client/task/study_queue_get_task.java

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

|----|    | a/WaniKani/src/tr/xip/wanikani/utils/Fonts.java

[INFO][13:06:17] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/utils/Fonts.java' from 'FilenameBear'.

[WARNING][13:06:17] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.|    |++++| b/WaniKani/src/tr/xip/wanikani/utils/fonts.java

WaniKani/res/drawable/radical_progress_horizontal_holo_light.xml

|  17| <layer-list•xmlns:android="http://schemas.android.com/apk/res/android">

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/widget/adapter/NavigationSecondaryItemsAdapter.java

[INFO][13:06:18] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/widget/adapter/NavigationSecondaryItemsAdapter.java' from 'FilenameBear'.

[WARNING][13:06:18] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

|    |++++| b/WaniKani/src/tr/xip/wanikani/widget/adapter/navigation_secondary_items_adapter.java

WaniKani/res/drawable/progressbarincorrect_progress_indeterminate_horizontal_holo_light.xml

|  20| ••••••••xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android[WARNING][13:06:18] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/layout/fragment_kanji.xml

|   2| <RelativeLayout•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/widget/adapter/KanjiAdapter.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/widget/adapter/kanji_adapter.java

[INFO][13:06:18] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/widget/adapter/KanjiAdapter.java' from 'FilenameBear'.

[WARNING][13:06:18] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/drawable/selector_background_white.xml

|   3| <selector•xmlns:android="http://schemas.android.com/apk/res/android"•android:enterFadeDuration="@android:integer/config_shortAnimTime"•android:exitFadeDuration="@android:integer/config_mediumAnimTime">

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

[WARNING][13:06:18] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/drawable/list_pressed_white.xml

|   3| <shape•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/utils/Utils.java

[INFO][13:06:18] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/utils/Utils.java' from 'FilenameBear'.

[WARNING][13:06:18] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

|    |++++| b/WaniKani/src/tr/xip/wanikani/utils/utils.java

WaniKani/res/layout/item_radical.xml

|   2| <FrameLayout•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

[WARNING][13:06:18] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/layout/dialog_how_to_get_key.xml

|   3| ••••xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

[WARNING][13:06:18] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/layout/number_picker.xml

|   3| <LinearLayout•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android[WARNING][13:06:18] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/layout/activity_first_time.xml

|   1| <LinearLayout•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/client/task/VocabularyListGetTask.java

[INFO]|    |++++| b/WaniKani/src/tr/xip/wanikani/client/task/vocabulary_list_get_task.java

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/database/task/callback/ItemsSaveTaskCallbacks.java

[13:06:18] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/client/task/VocabularyListGetTask.java' from 'FilenameBear'.

[INFO][13:06:18] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/database/task/callback/ItemsSaveTaskCallbacks.java' from 'FilenameBear'.

|    |++++| b/WaniKani/src/tr/xip/wanikani/database/task/callback/items_save_task_callbacks.java

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/graphics/bitmap/transform/BlurTransformation.java

[INFO][13:06:18] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/graphics/bitmap/transform/BlurTransformation.java' from 'FilenameBear'.|    |++++| b/WaniKani/src/tr/xip/wanikani/graphics/bitmap/transform/blur_transformation.java

|    | [NORMAL] FilenameBear:

[INFO]|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/database/task/StudyQueueLoadTask.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/database/task/study_queue_load_task.java

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/models/SRSDistribution.java

[13:06:18] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/database/task/StudyQueueLoadTask.java' from 'FilenameBear'.

[INFO][13:06:18] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/models/SRSDistribution.java' from 'FilenameBear'.

|    |++++| b/WaniKani/src/tr/xip/wanikani/models/s_r_s_distribution.java

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/database/task/SrsDistributionSaveTask.java

[INFO][13:06:18] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/database/task/SrsDistributionSaveTask.java' from 'FilenameBear'.|    |++++| b/WaniKani/src/tr/xip/wanikani/database/task/srs_distribution_save_task.java

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/client/task/RadicalsListGetTask.java

[INFO][13:06:18] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/client/task/RadicalsListGetTask.java' from 'FilenameBear'.

|    |++++| b/WaniKani/src/tr/xip/wanikani/client/task/radicals_list_get_task.java

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/app/activity/MainActivity.java

[INFO][13:06:18] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/app/activity/MainActivity.java' from 'FilenameBear'.|    |++++| b/WaniKani/src/tr/xip/wanikani/app/activity/main_activity.java

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/userscripts/MistakeDelay.java

[INFO][13:06:18] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/userscripts/MistakeDelay.java' from 'FilenameBear'.

|    |++++| b/WaniKani/src/tr/xip/wanikani/userscripts/mistake_delay.java

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/widget/adapter/RadicalsAdapter.java

[INFO][13:06:18] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/widget/adapter/RadicalsAdapter.java' from 'FilenameBear'.|    |++++| b/WaniKani/src/tr/xip/wanikani/widget/adapter/radicals_adapter.java

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/models/CriticalItemsList.java

[INFO][13:06:18] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/models/CriticalItemsList.java' from 'FilenameBear'.

|    |++++| b/WaniKani/src/tr/xip/wanikani/models/critical_items_list.java

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/utils/Blur.java

[INFO][13:06:18] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/utils/Blur.java' from 'FilenameBear'.

[WARNING][13:06:18] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

|    |++++| b/WaniKani/src/tr/xip/wanikani/utils/blur.java

WaniKani/res/drawable/shadow_bottom.xml

|   2| <shape•xmlns:android="http://schemas.android.com/apk/res/android">

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

[WARNING][13:06:18] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/drawable/oval_guru.xml

|   3| <shape•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

[WARNING][13:06:18] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

[WARNING][13:06:18] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/layout/actionbar_dual_no_icon.xml

|   3| <LinearLayout•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

WaniKani/res/layout/actionbar_dual_no_icon.xml

|   4| ••••xmlns:tools="http://schemas.android.com/tools"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/tools

[WARNING][13:06:18] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/drawable/list_focused_oval.xml

|   3| <shape•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android[WARNING][13:06:18] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/anim/fade_controller.xml

|   3| <layoutAnimation•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android[WARNING][13:06:18] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/drawable/selector_background_transculent.xml

|   3| <selector•xmlns:android="http://schemas.android.com/apk/res/android"•android:enterFadeDuration="@android:integer/config_shortAnimTime"•android:exitFadeDuration="@android:integer/config_mediumAnimTime">

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/database/task/callback/RecentUnlocksLoadTaskCallbacks.java

[INFO][13:06:18] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/database/task/callback/RecentUnlocksLoadTaskCallbacks.java' from 'FilenameBear'.

|    |++++| b/WaniKani/src/tr/xip/wanikani/database/task/callback/recent_unlocks_load_task_callbacks.java

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/managers/PrefManager.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/managers/pref_manager.java

[INFO][13:06:18] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/managers/PrefManager.java' from 'FilenameBear'.|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/client/WaniKaniService.java

[INFO][13:06:18] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/client/WaniKaniService.java' from 'FilenameBear'.

[WARNING][13:06:18] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.|    |++++| b/WaniKani/src/tr/xip/wanikani/client/wani_kani_service.java

WaniKani/res/layout/header_simple.xml

|   3| <LinearLayout•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

[WARNING][13:06:18] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

[WARNING][13:06:18] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/layout/activity_web_view.xml

|   2| <LinearLayout•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

WaniKani/res/layout/activity_web_view.xml

|   3| ••••xmlns:tools="http://schemas.android.com/tools"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/tools

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/database/task/StudyQueueSaveTask.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/database/task/study_queue_save_task.java

[INFO][13:06:18] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/database/task/StudyQueueSaveTask.java' from 'FilenameBear'.

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/widget/ObservableScrollView.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/widget/observable_scroll_view.java

[INFO][13:06:18] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/widget/ObservableScrollView.java' from 'FilenameBear'.

[WARNING][13:06:18] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/drawable/oval_burned.xml

|   3| <shape•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/preference/custom/RecentUnlocksNumberPreference.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/preference/custom/recent_unlocks_number_preference.java

[INFO][13:06:18] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/preference/custom/RecentUnlocksNumberPreference.java' from 'FilenameBear'.

[WARNING]

WaniKani/res/drawable/gradient_up.xml

|   3| <shape•xmlns:android="http://schemas.android.com/apk/res/android">

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/userscripts/IgnoreButton.java

[13:06:18] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

[INFO]|    |++++| b/WaniKani/src/tr/xip/wanikani/userscripts/ignore_button.java

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/database/task/ItemsSaveTask.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/database/task/items_save_task.java

[13:06:18] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/userscripts/IgnoreButton.java' from 'FilenameBear'.

[INFO][13:06:18] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/database/task/ItemsSaveTask.java' from 'FilenameBear'.

[WARNING][13:06:18] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/drawable/kanji_progress_horizontal_holo_light.xml

|  17| <layer-list•xmlns:android="http://schemas.android.com/apk/res/android">

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/models/StudyQueue.java

[INFO][13:06:18] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/models/StudyQueue.java' from 'FilenameBear'.

[WARNING][13:06:18] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

|    |++++| b/WaniKani/src/tr/xip/wanikani/models/study_queue.java

WaniKani/res/layout/activity_critical_items.xml

|   2| <LinearLayout•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | [WARNING][13:06:18] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.Broken link - unable to connect to http://schemas.android.com/apk/res/android

WaniKani/res/layout/item_kanji.xml

|   2| <FrameLayout•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | 

[WARNING]Broken link - unable to connect to http://schemas.android.com/apk/res/android

WaniKani/res/layout/item_kanji_remaining.xml

|   3| <RelativeLayout•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/database/task/callback/RecentUnlocksSaveTaskCallbacks.java

[13:06:18] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

[INFO][13:06:18] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/database/task/callback/RecentUnlocksSaveTaskCallbacks.java' from 'FilenameBear'.

[WARNING]|    |++++| b/WaniKani/src/tr/xip/wanikani/database/task/callback/recent_unlocks_save_task_callbacks.java

WaniKani/res/drawable/card_reviews_edittext_correct.xml

|   2| <layer-list•xmlns:android="http://schemas.android.com/apk/res/android">

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/app/fragment/KanjiFragment.java

|    |++++| b/WaniKani/src/tr/xip/wanikani/app/fragment/kanji_fragment.java

[13:06:18] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

[INFO][13:06:18] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/app/fragment/KanjiFragment.java' from 'FilenameBear'.

[WARNING][13:06:18] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

WaniKani/res/layout/fragment_message_card.xml

|   3| <LinearLayout•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | 

[WARNING]Broken link - unable to connect to http://schemas.android.com/apk/res/android

WaniKani/res/anim/fade_out.xml

|   3| <alpha•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/widget/adapter/RecentUnlocksArrayAdapter.java

[13:06:18] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

[INFO]|    |++++| b/WaniKani/src/tr/xip/wanikani/widget/adapter/recent_unlocks_array_adapter.java

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/dialogs/HowToGetKeyDialogFragment.java

[13:06:18] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/widget/adapter/RecentUnlocksArrayAdapter.java' from 'FilenameBear'.

[INFO][13:06:18] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/dialogs/HowToGetKeyDialogFragment.java' from 'FilenameBear'.

[WARNING]|    |++++| b/WaniKani/src/tr/xip/wanikani/dialogs/how_to_get_key_dialog_fragment.java

WaniKani/res/drawable/oval_radical.xml

|   3| <shape•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/database/table/LevelProgressionTable.java

[13:06:18] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

[INFO][13:06:18] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/database/table/LevelProgressionTable.java' from 'FilenameBear'.

[WARNING]|    |++++| b/WaniKani/src/tr/xip/wanikani/database/table/level_progression_table.java

WaniKani/res/drawable/ring.xml

|   3| <shape•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/app/fragment/card/ProgressCardNoTitle.java

[13:06:18] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

[INFO]|    |++++| b/WaniKani/src/tr/xip/wanikani/app/fragment/card/progress_card_no_title.java

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/app/fragment/card/CriticalItemsCard.java

[13:06:18] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/app/fragment/card/ProgressCardNoTitle.java' from 'FilenameBear'.

[INFO][13:06:18] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/app/fragment/card/CriticalItemsCard.java' from 'FilenameBear'.

[WARNING]|    |++++| b/WaniKani/src/tr/xip/wanikani/app/fragment/card/critical_items_card.java

WaniKani/res/layout/card_progress_no_title.xml

|   3| <LinearLayout•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/models/User.java

[13:06:18] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

[INFO][13:06:18] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/models/User.java' from 'FilenameBear'.

[WARNING][13:06:18] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

[WARNING]|    |++++| b/WaniKani/src/tr/xip/wanikani/models/user.java

WaniKani/res/layout/activity_progress_details.xml

|   2| <LinearLayout•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

WaniKani/res/layout/activity_progress_details.xml

|   3| ••••xmlns:tools="http://schemas.android.com/tools"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/tools[13:06:18] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

[WARNING]

WaniKani/res/drawable/list_pressed.xml

|   3| <shape•xmlns:android="http://schemas.android.com/apk/res/android"

|    | [MAJOR] InvalidLinkBear:

|    | Broken link - unable to connect to http://schemas.android.com/apk/res/android

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/models/WaniKaniItem.java

[13:06:18] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

[INFO]|    |++++| b/WaniKani/src/tr/xip/wanikani/models/wani_kani_item.java

|    | [NORMAL] FilenameBear:

|    | Filename does not follow snake naming-convention.

|----|    | a/WaniKani/src/tr/xip/wanikani/database/DatabaseManager.java

[13:06:18] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/models/WaniKaniItem.java' from 'FilenameBear'.

[INFO][13:06:18] Applied 'ShowPatchAction' on 'WaniKani/src/tr/xip/wanikani/database/DatabaseManager.java' from 'FilenameBear'.

[WARNING][13:06:18] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.|    |++++| b/WaniKani/src/tr/xip/wanikani/database/database_manager.java </pre>