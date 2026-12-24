---
title: "System Shield Antivirus Service Not Running? Try This"
description: "How to check and start the Windows service an antivirus depends on."
---
Antivirus programs work through a Windows service, which is a program that runs in the background. If it stops, protection stops too.

## Check the service

1. Press Windows + R, type services.msc and press Enter.
2. Look for entries that name iolo or System Shield.
3. Open the entry and look at Service status.
4. If it is stopped, choose Start.

Leave every other service alone. Changing the wrong one can cause new problems.

## Check Windows Management Instrumentation

iolo's own troubleshooting for System Mechanic start-up problems also checks the service called Windows Management Instrumentation. It should be running. If it will not start, iolo says Windows itself needs a repair.

## If the service stops again

- Write down the error number.
- Remove any second antivirus and restart.
- Reinstall the product from iolo.com.

Service is running but the switch is off? See [System Shield not turning on](/blog/system-shield-not-turning-on.html).
