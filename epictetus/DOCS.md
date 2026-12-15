# Epictetus

Epictetus adds child alerts for the driveway and the pool area to Reolink
cameras you already own. It runs at home, as an app inside Home
Assistant, and sends alerts to your family's phones through the Home
Assistant app.

It works in daylight only. Epictetus provides extra alerts to help you supervise children. Never rely on it in place of active adult supervision, fencing or other required barriers. It is not a swim
monitor and does not detect drowning. It is not a pool alarm and has not
been tested to any standard. It can miss a child or alert late, and it can
alert when nothing is wrong. Do not rely on it alone.

## What it does

- **Driveway.** A loud alert, sent once, when a child is in the driveway
  area while a vehicle the camera can see is moving. A normal-volume chime
  when a child enters the driveway area (one per visit, so a second child soon after may not get one). If it cannot tell whether a
  vehicle is moving, you get the chime only. If a speaker is plugged into
  the Epictetus computer, the loud alert also sounds an alarm tone there.
- **Pool area.** A phone alert when a child is in the pool area, even with
  an adult there. It is loud on the phone that set up the pool and normal
  on the others. Tap **I'm supervising** on the alert, or on the pool's
  card in the app, to pause pool alerts for 1 hour. Five minutes before
  the end you get a quiet reminder with **End swim** and **Extend 1 hour**.
  **End swim** turns pool alerts back on at once. Other areas keep
  alerting. Tapping it means you are there with the child. A chime plays on
  a speaker plugged into the Epictetus computer. There is no alarm tone
  at the pool.
- **Each evening** it tells you it has stopped for the night. You can also
  switch on a morning message, "Epictetus is monitoring".

It looks for young children. It can mistake a child for an adult, or an adult for a child. A person it cannot read clearly gets no
driveway alert; at the pool, they get one quiet notice.

Your camera video is kept on your Epictetus computer. Alerts send words to your phones
through Home Assistant; the phone fetches the alert picture from your own
Epictetus computer. A short video and picture of each alert are kept there
for 7 days, then deleted. To keep one, open the event in Epictetus and
tap **Save this video**: it saves to your phone or computer. To turn this off, set "Keep a picture with each
event" to off in Epictetus's **Configuration** tab.

---

## Start here

1. **What you need:** Home Assistant OS, 2026.10.2 or newer, on a 64-bit
   Intel or AMD computer, with several GB of free space (the Epictetus
   image is about 3 GB; leave room for updates); the Mosquitto app (free,
   from the app store); a Reolink camera with its own person detection on,
   connected through a Reolink NVR, with its smallest object size set
   small enough for a child (tested with one Reolink NVR and one Reolink
   P334 camera; other models are untested); the Home Assistant app on each
   phone that should get alerts.
2. **Install:** in Home Assistant open **Settings → Apps → App store**,
   open the menu (top right), choose **Repositories**, add the Epictetus
   repository address, then find **Epictetus**, install it, and start it.
3. **Start Epictetus** and turn on **Show in sidebar**. You connect your
   cameras inside Epictetus, during setup (below); the Configuration tab
   needs nothing.
4. **Choose a password** of ten characters or more when Epictetus opens.
   Do this from the Home Assistant sidebar. From another device on your
   network, Epictetus first asks for a setup code: it is on the **Log**
   tab of the Epictetus page in Home Assistant's Settings.
5. **Connect your cameras:** type the address, login name and password of
   your Reolink recorder (or of the camera, if it has no recorder), then
   press **Connect**. If Home Assistant's own Reolink integration already
   knows your recorder, or Epictetus finds it on your home network, it
   offers its address. Epictetus shows a
   picture from each camera that answers and says whether the cameras'
   own person and vehicle detections are arriving. If it cannot connect,
   it says why and lists what to check. Reserve the recorder's address in
   your router (often called a DHCP reservation) so it never changes.
   The login must be the recorder's own admin account, not a Reolink Cloud
   sign-in. If your password has one of these characters, Epictetus warns
   you as you type, because it can break the video: `# & % ^ " \ / | { } < >`,
   a backtick, or a space. A camera with no recorder has not been tested yet.
   If Epictetus cannot save the connection itself, type the same address,
   login name and password in its **Configuration** tab instead, with the
   first camera's channel: the Reolink app's channel number MINUS ONE
   (CH1 is 0, CH4 is 3); 0 is the default. Then restart Epictetus.
6. **Set up each camera:** tap its picture, choose **Driveway** or
   **Pool**, draw the area, mark anything raised, tap something that never moves, walk
   the area as setup shows you, choose who gets alerts, and send a test.
7. **Make sure your phone rings:** setup sends a test alert to each phone
   and does not finish until someone confirms it arrived. Then test the
   loud alert with **Send a critical test**: on iPhone allow **Critical
   Alerts** for the Home Assistant app; on Android turn on **Override Do
   Not Disturb** for the Home Assistant app's alarm channel.

At night no alerts or chimes about children are sent.

A camera must see one level of ground. A camera that also sees a higher
level, such as a balcony above the driveway, is not supported yet:
Epictetus cannot tell a child from an adult up there.

### Alerts away from home

Alerts reach your phone anywhere. But when you are away from home, the
alert's buttons, its picture and the event video work only if your phone
can reach Home Assistant from outside. Without that, the buttons spin
("Loading Actions...") until you are home. To use them anywhere, choose
one:

1. **Home Assistant's own remote access subscription** (paid, the
   simplest): sign in under **Settings** in Home Assistant. The Home
   Assistant app on your phone then works away from home by itself.
2. **Tailscale** (a free personal plan): **Settings → Apps → App store**,
   find Tailscale, install it, start it, open its page and sign in.
   Install Tailscale on your phone and sign in with the same account. In
   the Home Assistant app on your phone, open Settings, then Companion
   App, then your server, and set the External URL to the computer's
   Tailscale address with port 8123.
3. **Your own web address** (if you already have one that works from
   outside): in Home Assistant, Settings, then System, then Network, then
   Home Assistant URL. Enter your address in the Internet box.

Then check it: in Epictetus, open Menu > Alerts and press **Check away
from home**. A test alert goes to your phone. Turn Wi-Fi off on that
phone, press **Confirm received** on the test alert, then open the Home
Assistant app on it. Epictetus says when your phone has answered from
outside. If the button does not load, the phone cannot reach Home
Assistant yet.

### A backup way to reach your phone (optional): Pushover

Epictetus sends alerts through the Home Assistant app on your phone. You
can add Pushover as a second way. It is off unless you set it up, and
most homes do not need it.

**What it does.** When Home Assistant refuses an alert or does not answer
(for example, while Home Assistant is restarting), Epictetus sends the
same words through Pushover instead. An alarm that would ring loudly on
your phone comes as a Pushover emergency message, which repeats every
minute, for up to 50 minutes, until you acknowledge it in Pushover. Pool alerts and other
alerts come as an ordinary Pushover message.

**What it does not do.**

- It is not used when Home Assistant accepts the alert and the alert is
  then lost on its way to your phone (for example, when your home
  internet is down). Epictetus sees that only afterwards, and sends the
  alert again through Home Assistant when it can.
- A Pushover message has no Epictetus buttons and no picture. To say
  "I'm supervising", open Epictetus.
- If the box has no internet, Pushover cannot help either.

**Setting it up.**

1. Install the Pushover app on each phone and make a Pushover account.
   Pushover is a separate paid app with a free trial.
2. On the Pushover website, create an app (any name, such as
   "Epictetus") and copy its app key (Pushover's page calls it the
   "API Token/Key"). Epictetus does not supply one: each home uses its
   own.
3. In Epictetus, open **Menu → Advanced → Alert settings → More alert
   settings**. Paste the app key under **Pushover backup (optional)**
   and press **Save app key**.
4. For each person, copy their Pushover user key from the Pushover app
   and add it next to their phone in Epictetus.
5. Restart Epictetus (**Settings → Apps → Epictetus → Restart**).

To stop using it, press **Remove app key** under **Pushover backup** and restart
Epictetus.

### Each start checks the road to your phones

About a minute after Epictetus starts (after every update, too), it
sends each phone on your list a silent message through Home Assistant.
You will not see or hear it. If Home Assistant reports that it could not
pass it on, Epictetus shows "Alerts can't reach you" for that phone. See
**My phone did not ring** below.

---

## What Epictetus checks before it monitors

Epictetus would rather say it is not monitoring than carry on when it cannot trust what it sees. These are the checks it makes.

**Setup does not finish until:**
- a test alert has reached a phone and someone has confirmed it arrived;
- someone has read and accepted "What Epictetus can and cannot do" on every camera;
- you have chosen a password of ten characters or more.

**A camera says NOT MONITORING until:**
- its address, login name and password are filled in;
- its channel is a number from 0 to 63;
- its setup walk is done. A walk is not used if anyone else is in the area, or if the person walking is cut off or hidden. Walk again with nobody else in the area;
- its picture is arriving and its own person detection is updating;
- its picture has turned to colour in the morning;
- every camera has a clear picture (in the morning, all cameras start together);
- it has not moved. If it was knocked, put it back and use **Walk again**;
- if you ran the empty-picture check and the camera reported a person where nobody was, inside an area you drew: move or cover what is there, then check the empty picture again.

**For a pool area, also:**
- its limits have been read and accepted;
- someone has walked on the ground inside the pool area;
- the camera can see all the ground inside the pool area where a child could stand. If part of it is too far away or too small to see, the pool does not switch on, and it tells you which part;
- one camera for each pool. A second camera on the same pool is refused.

**Times it does not monitor, on purpose:**
- At night. It works in daylight only, and no alerts or chimes about children are sent at night.
- When you switch an area off. No alerts fire for it, including emergencies.
- When the licence has stopped, after fourteen days of notices. Home says NOT MONITORING and why.

**Where it does not guess:**
- Some people it cannot read clearly:
  - someone outside the area you walked, or very close to the camera;
  - someone behind a parked car;
  - someone on something raised;
  - someone sitting, lying down or bent over;
  - someone who has just come into view.
  On the driveway such a person gets no chime and no alert. At the pool area they get one quiet notice.
- On the driveway, if it cannot tell whether a vehicle is moving, you get the chime only.
- At a gate, if the camera loses sight of a child for a moment right at the gate and first sees them again beyond it, it may not alert. When you set up a gate, draw the area beyond it too.

**When it refuses, it tells you.**
- The reason shows next to the camera.
- If a camera has not been monitoring for two minutes in daylight, your phone is told once, with the reason.
- If your power, network or Home Assistant is off, Epictetus cannot tell you. "Warn me if Epictetus stops" on Home sets up a warning from Home Assistant itself.

---

## When something is not right

If Epictetus will not start at all, see **If Epictetus will not start**
further down this page.

### 1. Epictetus says a camera is NOT MONITORING

When Epictetus cannot trust what a camera is telling it, it stops and
says so, rather than carrying on as if it could see. While a camera says
NOT MONITORING, no alerts or chimes about children in that camera's areas
are sent. The reason is shown next to the camera. If a camera has not
been monitoring for two minutes in daylight, Epictetus tells you once on
your phone, with the reason.

| What you see | What it means | What to do |
|---|---|---|
| starting up: waiting for the camera's first pictures | Epictetus has just started. | Wait a minute. If it does not change, read the next rows. |
| the camera is not set up yet | The recorder's address or password is missing. | Open Epictetus and connect your cameras in setup (Menu, then Add a camera). |
| the camera channel option is not a channel number | The channel is not a number from 0 to 63. | Set the channel to the Reolink app's channel number minus one (CH1 is 0, CH4 is 3). Restart Epictetus. |
| Epictetus cannot reach the camera | The camera or recorder is off, unplugged, or off the network. | Check it has power and network, and that you can see it in the Reolink app. Epictetus tries again by itself. |
| too many sign-ins to the camera this hour | Epictetus has signed in to the camera too often and is waiting. | Wait. Do not restart Epictetus over and over: each restart is another sign-in. |
| the camera's picture stopped arriving | The camera stopped sending for a while. | Usually it comes back by itself. If it happens often, use a network cable instead of Wi-Fi. |
| the camera's own person detection stopped updating | The camera is sending pictures but its person detection has frozen. | Restart the camera from the Reolink app. Check its person detection is still on. |
| the camera changed how it reports people | The camera sent its person detection in a different form, which can happen after a camera update. A short glitch clears by itself. If it lasts a minute, a banner asks for a walk test. | Do the walk test the banner describes, then press **I did the walk test**. |
| it is checking that the camera has not moved | Something it uses to check the camera's position has changed. | If this lasts more than a few minutes, check the camera has not been knocked. If it moved, put it back and use **Walk again**. |
| Night picture, waiting for colour | The camera has not switched back to its colour picture yet. | Nothing: it starts by itself a few minutes after the camera's picture turns to colour. |
| the camera reader did not start | The part that talks to the camera failed. | Restart Epictetus. If it happens again, send a support file (section 5). |

A restart is **Settings → Apps → Epictetus → Restart**.

A knocked camera does not always show a reason. If the camera has been
bumped, moved or cleaned, use **Walk again** even if it says MONITORING.

### 2. Epictetus shows a person it cannot read clearly

Where Epictetus cannot read someone clearly, it does not guess. It cannot
read a person clearly:

- outside the area you walked, or farther away than the walk went,
- very close to the camera,
- standing behind a parked car, where the car hides their legs (until
  they step clear of it),
- on something raised (a trampoline, a deck, a car bonnet),
- sitting, lying down or bent over,
- just after they come into view, before it has a clear look.

On the driveway, a person it cannot read clearly gets **no chime and no
alert**. If this happens often where children play, walk that part of the
area again (section 3).

### 3. How to walk the area again

Walk again after the camera is moved, knocked, re-aimed or cleaned (even
if it still says MONITORING), after a camera update that changed how it
reports people, or when people are often not read clearly somewhere
children go.

1. Open Epictetus and go to **Settings → Cameras**.
2. Press **Walk again** next to the camera.
3. Walk the area as you did at setup, covering where children go.
4. If it lists spots it could not see well, use **Re-walk these spots**.
   Re-walking adds to the walk you already did.
5. Check the camera says MONITORING again before you rely on it.

### 4. My phone did not ring

1. In Epictetus, send a test alert (Settings) and check your phone.
2. On iPhone, check **Critical Alerts** is allowed for the Home Assistant
   app.
3. On Android, turn on **Override Do Not Disturb** for the Home Assistant
   app's alarm channel.
4. Check the phone is signed in to this Home Assistant in the Home
   Assistant app.
5. If Home says "Alerts can't reach you", choose the phone again under
   **Choose phones**.
6. Remember: at night no alerts or chimes about children are sent.

### 5. Asking for help

If Epictetus is running, use **Settings → Support file → Download
support file**. It holds no video and no images, and camera passwords
are removed. **See what is in it first** shows every file inside before
you send anything. Include what you saw, and roughly when.

---

## If Epictetus will not start

**After an update from 0.1.183 or older:** if **How people are found** was
set to cascade, Epictetus will not start, because cascade is no longer
offered. Open **Settings → Apps → Epictetus → Configuration**, choose
camera_box, save, then start Epictetus.

Check **Settings → Apps → Epictetus → Log** first: it says why in plain
words. If the log itself will not load, run these from **Settings →
Apps → Terminal & SSH**:

```bash
ha supervisor logs           # Home Assistant's own log: a stuck update or a full disk shows here
ha apps logs <name>          # Epictetus's log; <name> is the one shown on its Info page, ending in _epictetus
ha apps restart <name>
```

Common causes, in the order to check them:

- **Not enough free disk or memory.** Epictetus checks this at start-up
  and will not run short; the log says what is short, for example
  *"1.8GB free disk available, 2.0GB required minimum."* Free up space
  (Settings → System → Storage) and restart. Minimums: 2 CPU cores, 2 GB
  RAM, 2 GB free disk.
- **A Home Assistant update changed something underneath it.** Check
  Epictetus's Changelog for the version you updated to; if nothing there
  explains it, look in `ha supervisor logs`.
- **Something else has the camera's session.** If the log says the camera
  login was refused or dropped, check nothing else is connected to the
  NVR in the same way (a second Home Assistant, a second copy of
  Epictetus).
- **The camera was not reachable yet.** Epictetus waits and tries again
  when the camera powers on after the computer; give it a minute.

Do not delete anything in Epictetus's data folder to fix a start-up
problem: your drawings, walks and settings live there.

**Restoring onto a new or rebuilt computer.** A Home Assistant backup, or
the file from Epictetus **Settings → Backup & restore → Download
backup**, brings back your cameras, areas, walks and settings, but not
the Epictetus sign-in password: after a restore, open Epictetus and set a
new password first. A backup still holds your camera login, so keep
backup files to yourself and use Home Assistant's encrypted backups.

## Getting help

If Epictetus is running, two cards at the bottom of Epictetus
**Settings** do the gathering for you:

- **Support file → Download support file** saves one file describing
  this system for support. It holds no video and no images, and camera
  passwords are removed. **See what is in it first** lists every file
  inside before you send anything.
- **Send logs to Epictetus** sends the detailed logs to Epictetus
  support, locked so only Epictetus can read them. They hold no video or
  images. Nothing is sent unless you tap **Send logs**.

If Epictetus will not start, send the log line, the Epictetus version
(Info page) and the Home Assistant version (Settings → System → Repairs →
⋮ → System information) instead.

Epictetus is not made or endorsed by Reolink or by Home Assistant.
Engineering notes for the people building Epictetus are in the source
repository (docs/ADDON_ENGINEERING_NOTES.md), not here.
