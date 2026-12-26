# No-AI-License

A collection of software licenses with added No AI terms. They do not grant AI vendors any permissions, and they do not allow the software to be used to train or develop AI models.

| License | Identifier for manifests | Others may sell it | What they must share |
|---|---|---|---|
| [MIT + No AI](MIT-No-AI/LICENSE) | `LicenseRef-MIT-No-AI` | Yes | Nothing |
| [Apache 2.0 + No AI](Apache-2.0-No-AI/LICENSE) | `LicenseRef-Apache-2.0-No-AI` | Yes | Nothing, but changed files must say so |
| [MPL 2.0 + No AI](MPL-2.0-No-AI/LICENSE) | `LicenseRef-MPL-2.0-No-AI` | Yes | Source of the licensed files they distribute, including their changes to them |
| [GPL + No AI](GPL-3.0-No-AI/LICENSE) | `LicenseRef-GPL-3.0-No-AI` | Yes | Source of the whole work, when they distribute it |
| [AGPL + No AI](AGPL-3.0-No-AI/LICENSE) | `LicenseRef-AGPL-3.0-No-AI` | Yes | As GPL, and also when they run a modified version as a network service |
| [No Resale + No AI](No-Resale-No-AI/LICENSE) | `LicenseRef-No-Resale-No-AI` | **No** | Nothing |

## Which one to use

- **MIT + No AI:** short and permissive. Others can build closed-source products on your code.
- **Apache 2.0 + No AI:** also permissive, with an explicit patent license. Suits libraries that companies will adopt.
- **MPL 2.0 + No AI:** changes to your files stay open, while the rest of a product can be closed. Suits engines, libraries and plugins.
- **GPL + No AI:** whole programs built on your code stay open. Suits desktop apps and command-line tools.
- **AGPL + No AI:** like GPL, and closes the gap for web apps and servers.
- **No Resale + No AI:** free to use, change and share, including inside a business, but nobody else may sell it or a product that is substantially it.

Whichever you pick, you can still sell your own code, or sell separate commercial licenses to it, as long as you hold all the copyright.

## How to use one

1. Copy the `LICENSE` file into the root of your project.
2. Replace `<year>` and `<copyright holders>` with your own details.
3. Put the identifier above in your package manifest, or point the manifest at the file (for npm, use `"license": "SEE LICENSE IN LICENSE"`).

Before changing the license of an existing project, get the agreement of everyone who holds copyright in it. Copies already released keep the license they were released under.

## Limits

- These licenses are source-available, not open source: the Open Source Definition does not allow excluding groups or uses.
- They are not published or endorsed by the authors of the licenses they build on, including the Free Software Foundation, the Apache Software Foundation and the Mozilla Foundation.
- None of them can be combined with GPL or AGPL code owned by others.
- In the MPL, GPL and AGPL versions, the No AI terms override clauses that would otherwise forbid or remove extra restrictions. That override is untested.
- They have not been reviewed by a lawyer. This is not legal advice.
