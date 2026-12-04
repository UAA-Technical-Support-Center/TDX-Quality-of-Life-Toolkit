# TDX Quality of Life Toolkit

A Tampermonkey userscript (`tdxQolToolkit.user.js`) that improves TeamDynamix ticket, update, edit and KB pages. It's for any TDX instance, not only UA's.

## Rules

- Keep it instance-neutral: no UA host names, app IDs, group IDs or UA-only features. Those belong in the separate UA TDX QOL script. The domain is detected at run time, and anything instance-specific (like the Client Portal app ID) is a per-user setting.
- Every feature is a module registered with `registerModule({ id, label, defaultEnabled, matches, init })` at the marked spot. Each one can be turned off from the Tampermonkey menu; changes apply on reload, and nothing is torn down live.
- Keyboard shortcuts never fire while someone is typing in a field or the comment editor, and don't take over Ctrl, Alt or Cmd combinations (Ctrl+Alt+S is the one exception, and the README explains why).
- TDX is a live system. When testing, don't save changes to real tickets without the owner's say.

## Releasing

- `@updateURL` points at main, so a merge to main ships to every user. Work on a branch and open a pull request.
- Every change bumps `@version`: minor for a new feature, patch for a fix.
- Update the README section for the page the change affects, in the same pull request.
- Add yourself to `@author` if you're not there.
