# Changelog

## 0.1.254

- Event page: the alert's video now starts with its picture. If the video will not play, the picture stays instead of a blank box.
- Alerts page: the line about how fast your alerts were is gone.
- Alerts page: the pool pause buttons now say 15 minutes, 30 minutes and 1 hour. They pause pool alerts and nothing else.
- Driveway and Gate alerts stay on while pool is paused. Pool alerts come back on by themselves.
- Home: camera coverage warnings moved from the front strip to each camera's own page. The coloured ground on the picture stays.
- New Pause chimes: choose 15, 30 or 60 minutes to stop quiet child-in-area chimes and pushes on every camera.
- Loud alerts stay on during Pause chimes: the driveway moving-car alert, the Gate alert and the pool alert.
- Each camera shows when the pause ends, with a Resume button. It ends by itself within 60 minutes.
- Alert details are simpler. They no longer show timing figures or a person's size.
- Quiet pushes that cannot reach your phone within 60 seconds are now dropped, not delivered late. Loud alerts still retry for 10 minutes.
- Gate: no false "Someone left the property." when a child steps behind an adult standing there.

## 0.1.253

- Driveway: faster alerts when a child is standing still as a vehicle starts moving.
- Gate: fewer false exit alerts when the camera briefly loses track of a child.
- Gate: better exit detection when two children are close together.
- Driveway pictures now also keep a still of each parked car. They stay on this box for 7 days. They never go in a backup.

## 0.1.252

- Driveway pictures around each moving-car reading now stay on this box for 7 days. They help find false car alerts. They never go in a backup.

## 0.1.251

- The lowest child setting you can choose is now higher.
- Each alert now sends one push. There are no repeat or reminder pushes.
- Camera sirens that are working no longer show as not reachable.
- A push that failed is sent again only within 10 minutes. A restart no longer repeats an open alarm.
- The alarm page now shows the picture taken at the alarm moment.
- Alerts now carry their picture in the first push.
- Without a valid paid or trial licence, Epictetus sends no alerts. Home says so in red.
- Each alert and each held chime now writes a short note in the add-on log saying why.
- Tapping an alert's push now plays its video, for every camera.
- Alert videos are no longer lost when the box is busy.
- Alert videos are now kept 30 days. Pictures are still kept 7 days.
- You can now share an alert's video from the Events page.
- Menu > Alerts now holds every alert switch, including each camera's chime.
- I'm supervising can now pause pool alerts for 15 minutes, 30 minutes or 1 hour.
- While pool alerts are paused, the top of every page says until when.

## 0.1.250

- One slow camera check no longer stops the other areas being checked.
- The driveway and the Gate now chime once per visit. If that chime said "Cannot tell yet", a child found later still gets one.
- New Gate switch, on by default: a chime when a child a little older than your setting goes out alone.
- The driveway alarm now ends when night starts, like the other alarms.
- Settings can now test the alarm sound. The driveway uses the house speaker. The Gate and pool use the camera's own siren.
- Home now says when pool or Gate alerts reach no phone. You cannot remove the last phone without a question.
- If a camera's software changes and it stops sending people, Home now says so.
- Settings now warns when the camera's smallest-person setting could miss a small child far away.
- Home now warns when a camera sends too few pictures a second.
- Alerts on Android phones now expire after 10 minutes instead of arriving late.
- The school-run chime now shows the time it happened.
- Each alert's record now shows how fast it was sent.
- The open-source licence notices are now complete.

## 0.1.249

- Alarms now show the time they happened. Tap one to open that moment.
- At the pool, a child is picked up again sooner when the camera gives them a new number.
- If a camera's pictures fall behind, it now shows as not monitoring until it catches up.
- Just after a restart, a camera says "Starting the camera" instead of showing a fault.
- An offline phone or a planned restart no longer shows as a camera fault.

## 0.1.248

- A child going out the Gate now sets off the alarm.
- At the Gate, if Epictetus can't tell if someone going out is a child, the main phone chimes.
- If a Gate alarm is still waiting for your tap, a second child going out does not sound it again.
- The alarm screen now shows the time and the picture saved with the alarm, not a black live view.
- The child setting now starts higher, and you can change it in Settings. One choice covers every camera.
- A setup walk now ends at its time limit, and cancelling near the end keeps the result.
- Every camera is checked at the same speed.

## 0.1.247

- The setup picture now appears when you pick a new main camera before its area is drawn.
- The walk screen now says when your first walk is saved, and that a short check walk comes next.
- The check walk no longer fails when the camera labels you as a person and an animal at once.
- The check walk no longer counts one person as several when the camera gives them a new number.
- The check walk no longer fails because of a still object, or because of people outside the area you drew.
- The check walk now reminds you to be the only person in view.
- Deleting one camera no longer removes the setup of another camera with a similar name.

## 0.1.246

- Setup walks now work. Before this, every setup walk stopped part way with an error.
- If a licence key is refused, the reason is now kept in the log for support.

## 0.1.245

- If a camera update changes how it reports people, that camera stops monitoring until you walk it again.
- A Gate camera's chime now follows only its own Chime switch.
- If your subscription lapses, alerts keep running for 14 days, then stop with a clear notice.
- Once a day the box sends a short health check with camera model and firmware. No pictures, names or addresses.
- Small fixes.

## 0.1.244

- Fixed: a camera could show another camera's picture. Each camera now shows only its own picture, in setup and in alerts.
- If you set up a camera before this update, pick it once more. Until you do, that camera is not monitoring. Home shows which camera.
- If you keep the same choice (Driveway, Pool, Gate or Something else), you won't redraw or walk it again.
- Small security fixes.

## 0.1.243

- During setup, the phone settings that let an alert make a sound now come first, before the test alert.
- Pool alerts now say what they do: they repeat once if nobody taps I'm supervising.
- In school-run times, Home no longer says a chime will play when you have turned the chime off.
- Help improve Epictetus now shows exactly what it would send. If you delete your shared data, it tells you when that is done.

## 0.1.239

- After a night, the pool area now starts fresh at first light. Something the camera saw in the dark no longer sets off a morning alert.
- You can now draw the water inside your pool area. Epictetus will not alert for a toy floating in the pool.
- A child heading out to the street outside your school-run times always sets off the alarm.
- A new Settings card, Help improve Epictetus, lets you share how well Epictetus is working. It stays off unless you turn it on.
