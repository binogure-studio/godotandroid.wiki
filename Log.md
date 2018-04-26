Used tag for `adb log`:

|Service|Tag|
|---|---|
|Godot Android Share|GodotAndroidShare|
|Godot Android Network|GodotAndroidNetwork|
|Google achievements|GoogleAchievements|
|Google authentication|GoogleAuthentication|
|Google leaderboards|GoogleLeaderboard|
|Google snapshot|GoogleSnapshot|
|Facebook authentication|FacebookAuthentication|
|Facebook share|FacebookShare|
|Firebase current user|FirebaseCurrentUser|
|Firebase current analytics|FirebaseCurrentAnalytics|
|Firebase current authentication|FirebaseCurrentAuthentication|
|Firebase current invite|FirebaseCurrentInvite|
|Firebase current notification|FirebaseCurrentNotification|

Example of a logcat command filtering only the Google Authentication service

```sh
# We keep godot:V to listen to godot's log
adb -d logcat godot:V GoogleAuthentication:V AndroidRuntime:V ValidateServiceOp:V *:S
```
