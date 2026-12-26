# No-AI-License

A collection of software licenses with added No AI terms. They do not grant AI vendors any permissions, and they do not allow the software to be used to train or develop AI models.

| License | Identifier for manifests | Selling | Must share source |
|---|---|---|---|
| [MIT + No AI](MIT-No-AI/LICENSE) | `LicenseRef-MIT-No-AI` | Allowed | No |
| [AGPL + No AI](AGPL-3.0-No-AI/LICENSE) | `LicenseRef-AGPL-3.0-No-AI` | Allowed | Yes, when distributing the software or running a modified version as a network service |

## Which one to use

- **MIT + No AI** suits code that others should be free to build closed-source products on, such as a game engine or a library.
- **AGPL + No AI** suits code whose modified versions should stay open to their users. The copyright holder can still sell separate commercial licenses.

## How to use one

1. Copy the `LICENSE` file into the root of your project.
2. Replace `<year>` and `<copyright holders>` with your own details.
3. Put the identifier above in your package manifest, or point the manifest at the file (for npm, `"license": "SEE LICENSE IN LICENSE"`).

Before changing the license of an existing project, get the agreement of everyone who holds copyright in it. Copies already released keep the license they were released under.

## Limits

- These licenses are source-available, not open source: the Open Source Definition does not allow excluding groups or uses.
- They are not published or endorsed by the authors of the MIT License or by the Free Software Foundation.
- AGPL + No AI cannot be combined with GPL or AGPL code owned by others. Its No AI terms override the AGPL's "further restrictions" clause, which is untested.
- They have not been reviewed by a lawyer. This is not legal advice.
