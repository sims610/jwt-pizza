# Incident: 2026-12-05 11-10-40

## Summary

Between the hours of **11:10** and **11:36** on **2026-12-05**, approximately **100%** of users encountered pizza purchase failure. The event was triggered by a pizza factory change at 11:10. The pizza factory change contained a chaos test that tested the teams ability to respond to system chaos.

A bug in this code caused all pizza orders to fail with status 500. The event was detected by our Purchase Failures alert. The team started working on the event by reviewing the logs. This **SEV-1** incident affected **100%** of users.

## Detection

This incident was detected when the Creation Failure alert was triggered and Nathan Sims was paged.

Nathan didn't get the alert until he picked up his phone fron across the house, delaying response by approximately 19 minutes.

An SMS alert will be set up by Nathan so that response will be quicker.

## Impact

For **26 minutes** between **11:10** and **11:36** on **12/05/2026**, our users experienced failure while trying to order pizza.

This incident affected **all customers** (100% OF DINER USERS), who experienced failure to order pizzas.

**0 support tickers**, and **11 attempts** to order pizza were submitted.

## Timeline

All times are MST.

- _11:10_ - Chaos testing is started.
- _11:10_ - Pizza Creation Failure alert goes off.
- _11:28_ - Nathan sees the alert and begins response.
- _11:31_ - Nathan takes a look at the logs.
- _11:35_ - Nathan follows a link in the failure response titled "followLinkToEndChaos".
- _11:35_ - Chaos ends. Pizza Creation now works normally.
- _11:36_ - Pizza Failure alert is resolved.

## Response

After receiving a page at 11:10 MST, Nathan Sims came online at 11:28 MST in jwt-pizza.

Nathan Sims reviewed the log and discovered the link to end chaos testing.

## Root cause

The big in the system was caused by chaos testing of the production environment. This was initiated due to Nathan Sims signaling he was ready for the chaos the day before.

## Resolution

The team restored the ability to order pizza by following the link in the failure response to end the chaos.


## Prevention

This is the first incident we have seen in the system, so it is unrelated to any other previous incidents. We have also discovered the root cause.

## Action items

1. Chaos testing only on dev environment settings
1. Continual monitoring of pizza creation failure metrics.
