# Creative Studio

Start with the `studio` skill, or just describe the task.

## Sources

| Collection | Repository | Commit | License | Skills |
|---|---|---|---|---|
| ui-ux-pro-max | https://github.com/nextlevelbuilder/ui-ux-pro-max-skill | 81926e8 | MIT | 7 |
| emil | https://github.com/emilkowalski/skills | f2a50de | MIT | 21 |
| taste | https://github.com/leonxlnx/taste-skill | 952435f | MIT | 1 |
| garden | https://github.com/ConardLi/garden-skills | f2d7ade | MIT | 6 |
| motion | https://github.com/charlie947/motion-graphics-skills | 229022e | MIT | 15 |
| impeccable | https://github.com/pbakaus/impeccable | fd00b34 | Apache-2.0 | 1 |

License texts are in `licenses/`; some skills carry further font or asset licenses in their own folders.

## Changes from upstream

- Automatic hooks removed: impeccable's session/edit/stop hooks and the taste skill's stop hook.
- gpt-image-2: script paths in SKILL.md updated.
- Test folders and caches left out.
- Added the `studio` router skill.

## Needs

- Node 22+ and Chrome/Chromium for the taste skill checkers; Python 3 for ui-ux-pro-max; ffmpeg for video export.
- impeccable downloads a checksum-verified binary from its GitHub releases on first use.
- Paid or optional keys: OPENAI_API_KEY, GEMINI_API_KEY and others, depending on the skill.
