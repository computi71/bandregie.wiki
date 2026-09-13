# Running an instance

## How a change gets to the band

I never push straight to the instance my band uses. A change goes:

```
git push  →  staging  →  test  →  demo  →  test  →  live
```

Each stop is a chance to notice something before six people who are about to go
on stage do. Staging has data I can break; the demo is the last place where a
mistake is merely embarrassing.

**A checkout is not a deployment.** With Plesk's git extension I need both
steps, and fetching alone changes nothing on disk:

```
plesk ext git --fetch  -domain <domain> -name <repo>
plesk ext git --deploy -domain <domain> -name <repo>
```

Afterwards I read `VERSION` from the deployed directory — not the tag I pushed,
the file that is actually lying there. That is the only thing that proves the
deploy step did what its name says. I have been caught by this once.

## Version numbers

`MAJOR.MINOR.FIX`, and the middle digit is the one that carries meaning:

| what changed | digit |
|---|---|
| new behaviour, a feature, anything somebody would notice as new | **minor** |
| a defect repaired, wording corrected, a regression undone | **fix** |

Every release bumps `VERSION` **and** gets a git tag plus a release with notes
that say *why*, not what the lines do. A version without a tag is a version I
cannot go back to.

## The service worker

`httpdocs/sw.js` carries `const VERSION = 'bandregie-vNN'`. I raise it whenever
a cached asset changes — stylesheet, script, icon. The version is part of the
cache names, so raising it retires the old caches on the next activation. Forget
it and people keep seeing yesterday's page.

One cache deliberately has no version in its name: the one that holds the badge
count. It belongs to the person, not to the release, and is cleared only on sign
out. Wiping it with every update is how the number on the app icon disappears
after every deploy.

## Translations and seeds

German lives in `UI_STRINGS` in `app/bootstrap.php`. The other languages come
from `seed/translations/NN-*.sql`, replayed on every boot, and they only ever
*add* what is missing — a text a band corrected in the application is never
overwritten.

Three things I have to keep in mind when I touch one:

1. **The earliest seed wins.** Files are read in `glob()` order, which is
   alphabetical, so `112-` comes before `16-`. I number new files accordingly.
2. **Changing a shipped text takes two steps**: correct it in the original seed
   *and* add a guarded `DELETE` in a new file that removes only the old shipped
   value, so existing databases pick the new one up. Guarded by value, so a
   band's own wording survives.
3. **A new permission area needs its help text.** The help page renders one
   section per area and prints a missing text as its own key, in plain sight.
   Each area can have a second paragraph under `help_<area>_2` — that is the
   cheap way to add a topic without rewriting a grown text six times.
