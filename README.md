# Ontario, Francismie P.

# IT313 – Campus Connect Device Features

## Features included
- Profile photo from the gallery or camera.
- Photo URI saved with AsyncStorage so it remains after an app restart.
- Camera permission explanation before asking; blocked permission offers Open Settings.
- Location permission requested only after tapping **Check In**.
- Haversine distance calculation and a 200-meter check-in limit.
- Location status for locating, successful check-in, too far, denied, and unavailable cases.
- Local notification reminder using a time-interval trigger, Android notification channel, and cancel action.
- Notification response listener opens the matching Event Details screen and is removed when the app unmounts.

run the application:
   npm install
   npx expo start
