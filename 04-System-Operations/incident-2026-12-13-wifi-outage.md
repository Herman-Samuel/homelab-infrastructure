# Incident report: home Wi-Fi outage, 2026-12-13

## Summary

The home Wi-Fi went down while I was away. My wife, who has no IT background, restored it on her own by following the [internet outage guide](internet-outage-manual.pdf).

## What happened

1. She worked through the guide step by step, checking each device's lights.
2. At the Wi-Fi access point (box 4), she saw a blinking blue ring. The guide says a good one is solid blue.
3. She checked the Wi-Fi power adapter (box 5). Its light looked normal.
4. She reached the question about wired computers, then confirmed that her PC still had internet.
5. She unplugged the power adapter, plugged it back in as the guide says, then waited. Wi-Fi came back.

It first looked like the internet was down. The working PC showed that the internet connection was fine and the fault was on the Wi-Fi side.

## How this shows the guide worked

- **It did its job in a real outage.** The service was restored by the person it was written for, with the administrator away.
- **Pictures and light descriptions were enough.** She told me they were very helpful. She could compare what she saw with what "good" looks like, without knowing what any device does.
- **It narrowed down the fault.** The wired-computer question separated a Wi-Fi problem from an internet problem.
- **It chose the smallest fix.** Only one adapter was restarted. The router, switch and AT&T box stayed on, so wired devices stayed online.
- **A normal-looking light did not stop her.** The power adapter looked fine, but the guide still led her to restart it.

## What else it shows

- **Documentation is part of the system.** A network that only its builder can recover has a single point of failure: the builder.
- **Writing for the reader matters.** Numbered boxes, photos and plain descriptions turned a technical problem into a checklist.
- **The design notes held up.** The guide correctly said that the power adapter feeds the access point, so restarting it would restart the Wi-Fi.

## What it does not show

- **The root cause.** Restarting the adapter restored service, but I do not yet know why the access point started blinking.
- **That every outage is covered.** This was one incident with one kind of fault. The AT&T, router and switch steps were not put to the test.

## Follow-up

- Find out why the access point dropped, starting with its logs, cable and firmware.
- Watch for a repeat.
