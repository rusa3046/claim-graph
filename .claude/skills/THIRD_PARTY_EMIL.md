# Third-party skills: `emil` by Emil Kowalski

Every folder in this directory is vendored from
https://github.com/emilkowalski/skills at commit
`cdc447ac47ade70daa931b5134a56f9ba0b26e95` (2026-11-29), copied
byte-for-byte from that repository's `skills/` directory.

They are vendored rather than installed as a plugin because `/plugin` is
not available in cloud sessions, and a project skill loads from a fresh
clone with no install step. Pinning to one commit also means an upstream
change cannot alter agent behaviour here without a reviewed commit.

The skills cross-reference each other as siblings (`../choreograph/SKILL.md`),
so keep them side by side in this directory.

Five are user-invoked only (`disable-model-invocation: true`): `ask-emil`,
`learn-taste`, `pick-ui-library`, `prototype`, `review-animations`. Run them
as `/ask-emil` and so on. The rest also load automatically when relevant.

## Updating

```
git clone --depth 1 https://github.com/emilkowalski/skills /tmp/emil-skills
# read the diff against the folders here before copying anything over
cp -r /tmp/emil-skills/skills/* .claude/skills/
```

Then update the commit hash above.

## Licence

MIT License

Copyright (c) 2026 Emil Kowalski

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
