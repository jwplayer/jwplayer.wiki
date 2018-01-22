## Tech Debt Meeting Minutes - January 22, 2018
This is the kickoff tech debt meeting for 2018. To recap the purpose of these meetings, they are to:
1. Decide the tech future of the Player and associated pieces
2. Allow engineers constructively complain about development pain points
3. Increase awareness around technical flaws which have become normalized over time, and their potential solutions

The Player is a continuously evolving piece of technology that must stay on the edge to remain competitive - with respect towards both browser technology, and Javascript libraries. All topics of potential improvement are welcome, from code style and building to performance and process.


## Agenda
This section should be populated before the date of the meeting. As always, we'll review our filed tech debt items:

* https://github.com/jwplayer/jwplayer/labels/tech-debt
* https://github.com/jwplayer/jwplayer-commercial/labels/tech-debt


- https://github.com/jwplayer/jwplayer/issues/2084
- https://github.com/jwplayer/jwplayer/issues/2696
- https://github.com/jwplayer/jwplayer/issues/2204
- https://github.com/jwplayer/jwplayer/issues/2367



## Action Items
We should strive to keep our ideas realistic and actionable. These items can be specific towards the player ( `upgrade to webpack N`) or a general prescription (`read one relevant article per day`).

- Update documentation on how to build & run the debug Player (john)
- Cull old documentation & charts (evol)
- Update jobs/docs to reflect JW8 (or new name) instead of JW7 (?)
- Update release process docs with `preparerelease` steps (evol)
- Related: refactor state update method to reduce `if` nesting - (link ticket here pls) (karim)
- Greenkeeper 🌴 (get permissions from devops) (john)
- Delete old Airbnb style guide fork (which we no longer use) (john)
- Reevaluate headless chrome as a Phantom replacement (after we merge Yarn PRs) (hussam)
- Merge Yarn PRs so that we can use the latest version of Node (rob)
- Evaluate Ava (hussam)
- Do your homework (everyone)

## Notes