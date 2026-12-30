# HubSpot integration check

See what every app connected to your HubSpot has been doing: which records it creates, which properties it sets, and where it's causing problems. You run it in Claude, and it only reads.

![A timeline of the records each app created, with a list of problems below it](example/report.png)

This picture uses a made-up company. In your report, you pick an app or a problem, see the records behind it, and click one to open it in HubSpot. To try it, download [example/report.html](example/report.html) and open it.

## Try it in two minutes

If Claude is already connected to your HubSpot, paste this:

> Do an audit of my HubSpot integrations. Find every connected app that has created or changed records, on every record type including custom objects. For each app, tell me how many records it created, which properties it sets, and where two apps change the same property or add the same thing twice. Link the records so I can open them. Don't change anything.

## Get the full report

1. Download this repo (Code, then Download ZIP) and unzip it.
2. Zip the `hubspot-integration-check` folder by itself.
3. Upload that zip to Claude as a skill.
4. Ask Claude to check your HubSpot integrations.

You need the [HubSpot connector for Claude](https://knowledge.hubspot.com/integrations/set-up-and-use-the-hubspot-connector-for-claude). HubSpot says it requires a paid Claude plan, and a Super Admin may have to approve it.

The connector can also edit records. The skill tells Claude not to, but block the write tools in your connector settings before you start so it can't.

Your report will have real names in it, so share it only with people who already use your HubSpot.

## What it looks at

It isn't built around particular apps. Claude starts by asking your account what's there, then checks:

- every record type it can read, including custom objects
- every app that created records, including private apps
- apps that only change records other people made
- every property an app could set, including your custom ones
- records added twice, properties two apps keep changing, records assigned to people who left, and apps that quietly stopped

With your OK, it can also open HubSpot in a browser to read your connected apps list and the workflows that use them.

## Doesn't HubSpot already do this?

Partly. The Connected Apps page has charts of what your apps created and updated, and HubSpot's assistant can answer questions about them. Start there if you want a quick look.

In our account, the charts went back 60 days and didn't name properties. The assistant checked five contacts and told us it couldn't audit the whole account. This counts every record your apps created, then reads the change history to see what they set.

## What it can't do

- It counts every record, but it reads a sample of the change history. An app that rarely changes something could be missed. The report says how much it read.
- It can't see an app that only reads your data, unless you do the browser step.
- It can't see workflows without the browser step, and your HubSpot plan has to include them. We haven't tested that part on an account with workflows that use apps.
- So far we've only run these steps on our own account. If something breaks on yours, open an issue.

## Who made this

[Inbound Optimization](https://inboundoptimization.com). We set up and fix HubSpot. If your report turns up a mess, we'll go through it with you in a [free 30-minute audit](https://inboundoptimization.com/stack).

MIT license. It doesn't cover our name or logo.
