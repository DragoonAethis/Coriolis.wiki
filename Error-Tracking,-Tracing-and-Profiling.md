Eventually, you will end up with bugs and slow code. Coriolis comes integrated with two tools to help with that.


## Sentry

[Sentry](https://sentry.io/) is a mature error tracking, tracing and profiling solution - see [its docs](https://docs.sentry.io/) for more information.

- You can either get an account on [its hosted instance](https://sentry.io/) (this is what we do), or [self-host the entire thing](https://github.com/getsentry/self-hosted/).
- For the hosted option, a free account is enough for small instances.
- If you are a non-profit, you can also consider a [sponsored account](https://sentry.zendesk.com/hc/en-us/articles/23988131745051-Do-I-qualify-for-a-Sponsored-account) - [the primary system instance for the BT Foundation](https://bilety.fundacjabt.eu) is on the sponsored plan (thanks Sentry folks! <3 <3 <3)
- Hosted offers reasonable paid accounts - [pricing is here](https://sentry.io/pricing/). Note that the prices listed are for the team/organization + optional extra error/trace/storage quota, **NOT PER USER** - users are effectively free, quota is not.

We enable most of its backend features if you set `SENTRY_DSN` - if left unset, the integration will be completely disabled. See `SENTRY_` vars in [.env.dist](https://github.com/DragoonAethis/Coriolis/blob/main/.env.dist) for more information for what can be configured, and the [integration point in coriolis/settings.py](https://github.com/DragoonAethis/Coriolis/blob/main/coriolis/settings.py) for how it's done.

It is likely you will regularly notice the following errors:

- In dramatiq-crontab, the background task cron-like scheduler, `Received SIGTERM (15), shutting down…` exception gets thrown and is not handled when the app stops.
- We send emails in background tasks via [django-dramatiq-email](https://pypi.org/project/django-dramatiq-email/) to prevent the main thread for stalling during high load. In email sending jobs, SMTPDataError gets thrown whenever the SMTP server rejects a message. Dramatiq will retry the task a bit later, but Sentry will yell at you first.
- Whenever something wrong happens on the Przelewy24 side (our payment provider), you will likely encounter an exception somewhere within the `/event/{slug}/ticket/{ticket_id}/pay` view. Most of the time, retrying the payment operation helps, but this area needs further improvement as time allows.


## pyinstrument

If you notice a specific view heavily misbehaving, but you can't pinpoint what's wrong from Sentry traces and profiles, you can use the integrated [pyinstrument](https://github.com/joerick/pyinstrument) library to get a flame graph of a given request.

- Set the `PYINSTRUMENT_PASSWORDS` env var to a comma-separated list of profiling passwords. You can specify multiple passwords, but must use just one of these below.
- On any view, add `?profile=PASSWORD` to the URL to replace the usual rendered view output with pyinstrument's overview and flame graph.
- If the URL param is not set (or uses an invalid password), nothing will happen and the profiler does not get attached at all - no performance impact, happy users.
- The profiler pauses the app every 1ms and dumps the execution stack. When the profiler is attached, you can expect up to 50% slower execution on most views.