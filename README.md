# Downloads for OpenMetroOS

This repository holds the files that OpenMetroOS downloads by itself: new
versions of the system, and the apps in its Store. OpenMetroOS is a working
name.

You do not need to download anything here by hand. In OpenMetroOS, go to
**Settings > updates** for a new version, or open the **Store** for apps.

## What is here

The files are attached to two [releases](../../releases). They are not part of
the repository itself, so a clone stays small.

| Release | What is in it |
|---|---|
| `system` | The newest version of the system, for PCs (x86-64) and for ARM64 |
| `apps` | The Store's list of apps, and the apps |

If a release is missing, nothing has been published there yet.

## How the files are checked

Each of the two lists, `newest.signed` and `catalogue.signed`, is signed with a
key that is not on GitHub. OpenMetroOS checks that signature, and checks every
file against the signed list, before it uses anything. A file that was changed
or is incomplete is refused.

## Did a chat server send you here?

Some chat servers show this address when they ask whether OpenMetroOS may sign
in to your account. It only tells you which system is asking. Only agree if you
started signing in yourself.
