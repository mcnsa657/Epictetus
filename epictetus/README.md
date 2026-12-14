# Epictetus

Epictetus adds child alerts to Reolink cameras you already own. It runs on
your own computer at home, as an app inside Home Assistant, and sends
alerts to your family's phones through the Home Assistant app.

Epictetus provides extra alerts to help you supervise children. Never rely on it in place of active adult supervision, fencing or other required barriers. It is not a swim monitor and does not detect
drowning. It is not a pool alarm and has not been tested to any standard.
It can miss a child or alert late, and it can alert when nothing is wrong.

## What it does

- **Driveway.** A loud alert when a child is in the driveway area while a
  vehicle the camera can see is moving. A normal-volume chime when a
  child enters the driveway area (one per visit, so a second child soon after may not get one). If a speaker is plugged into the
  Epictetus computer, the loud alert also sounds an alarm tone there.
- **Pool area.** A phone alert when a child is in the pool area, even with
  an adult there. It repeats once if nobody taps "I'm supervising". A chime plays on a
  speaker plugged into the Epictetus computer. There is no alarm tone at
  the pool.
- **Each evening** it tells you it has stopped for the night. You can also
  switch on a message each morning.

## How it decides

It looks for young children. It can mistake a child for an adult, or an adult for a child. A person it cannot read clearly (hidden,
far away, carried) does not set off the driveway alert; at the pool it
sends one quiet notice.

It works in daylight only. At dusk it stops, and it starts again at first
light.

## Your video

Your camera video is kept on your Epictetus computer. Alerts send words to your phones
through Home Assistant, and the phone fetches the alert picture from your
own Epictetus computer (from outside your home only if you have set up
Home Assistant remote access). A short video of each alert is kept on your
Epictetus computer for 7 days, then deleted. You can turn this off.

## What you need

- Requires Home Assistant OS, on a 64-bit Intel or AMD computer.
- A Reolink camera with its own person detection switched on, connected
  through a Reolink NVR. Tested so far: one Reolink P334 camera through one
  Reolink NVR. Other models are untested.
- The Mosquitto app (free, from the Home Assistant app store).
- The Home Assistant app on each phone that should get alerts, with
  notifications allowed. Setup sends a test alert to each phone; a
  separate button tests the loud alert.

## Install

1. In Home Assistant, open **Settings → Apps → App store**, open the menu
   (top right), choose **Repositories**, and add this repository's address.
2. Find **Epictetus** in the store, install it, and start it.
3. Open Epictetus from the side bar and follow the setup.

## Help

Email support@epictetus.co.nz.

Epictetus is not made or endorsed by Reolink or by Home Assistant.
