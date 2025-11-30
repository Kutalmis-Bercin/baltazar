# Contributions to OpenFOAM&reg;

Many thanks for considering and taking the time to contribute
to OpenFOAM&reg;, the academy-/industry-leading forever-open-source
general-purpose fluid simulation software!

The following is a set of guidelines for contributing to OpenFOAM&reg;, which
is maintained and hosted by [Keysight Technologies UK Ltd.](https://www.keysight.com)
on GitLab. Please use the guidelines with your best judgment, and feel free to
propose changes to this document in a [merge request](https://docs.gitlab.com/user/project/merge_requests/).

[TOC]

## How to Contribute

### Reporting Bugs

> Please do not use the issue tracker for usage questions such as
"How do I set up this case?" or "Why is my solution diverging?". For usage
questions, please consider using community forums and user groups.

Following these guidelines helps the maintainers and the OpenFOAM&reg; community
understand your bug ticket, reproduce the issue, and facilitate its resolution.

Before creating your bug ticket, please check [the existing list of bugs](https://gitlab.com/openfoam/core/openfoam/-/issues?sort=created_date&state=all&first_page_size=20).

To create a bug ticket:

- Go to [`Issues`](https://gitlab.com/openfoam/core/openfoam/-/issues)
- Click [`New item`](https://docs.gitlab.com/user/project/issues/create_issues/) button on the top right panel
- Select the `bug` template from the `Description` panel
- Fill out the required template with as many details as possible, the
information it asks for help the maintainers and the OpenFOAM&reg; community
resolve the issue faster
- Hit the `Create issue` button on the bottom right panel

Please note that the majority of activities of maintainers on the submitted
issues are **voluntary**; therefore, (considerable) delays in responses may
occur.

### Resolving Existing Bugs

Maintainers are not experts of everything, but the OpenFOAM&reg; community is.
Please consider resolving [the existing bugs](https://gitlab.com/openfoam/core/openfoam/-/issues).

To this end, please action as follows:

- Choose an issue to work on
- Comment on the issue to let others know you are working on it to prevent
  duplicate effort
- Reproduce the issue
  - If you can't reproduce the issue or find simpler way to reproduce, comment
    on the issue. If you can, comment to confirm, noting your OpenFOAM&reg;
    environment if it's different.
- Isolate the culprit as narrow as possible, and report any progress
- If possible, determine the minimal and most effective code change required to
  correct the behaviour without introducing new issues and breaking the
  backward compatibility

### Contributing to the OpenFOAM&reg; Code

To add your contributions, either bug fixes or enhancements or brand-new
functionalities, you can follow the terminal-based steps below by substituting
`<>`-enclosed texts, or adopting any other suitable method that differs from
the list below, e.g. using
[GitLab UI based steps](https://docs.gitlab.com/user/project/repository/branches/):

- [Fork OpenFOAM&reg; repository](https://docs.gitlab.com/user/project/repository/forking_workflow/)
  - Go to [OpenFOAM&reg; repository](https://gitlab.com/openfoam/core/openfoam)
  - Click `Fork` button on the top right panel
  - Fill out the `Fork project` form - preferably with `Only the default branch master` option active
  - Click `Fork project` button at the bottom panel
- Clone the forked repository using the terminal (`git` needs to be available - see [basic git operations](https://docs.gitlab.com/topics/git/basics/)):

```sh
git clone https://gitlab.com/<your-user-name>/<your-fork-repo-name>.git <your-local-dir-name>
```

- [Create a feature branch and add your contributions to the branch](https://docs.gitlab.com/user/project/repository/branches/#create-a-branch):

```sh
cd <your-local-dir-name>
git switch -c <feature-branch-name>
git add -f <contribution-content>
git commit -m "ENH: <context-name>: <commit-message>"
```
- Push your feature branch to GitLab:
```sh
git push --set-upstream origin <feature-branch-name>
```
- [Open a merge request targeting the `develop` branch in the OpenFOAM&reg; repository](https://docs.gitlab.com/user/project/merge_requests/creating_merge_requests/)
- Fill out the required `merge request` template with as many details as possible
- Click `Submit merge request` button
- After your work merges, [unlink your fork](https://docs.gitlab.com/user/project/repository/forking_workflow/#unlink-a-fork) from its upstream repository or delete your fork if you don’t intend to make more contributions

### Licensing and copyright

- OpenFOAM&reg; is distributed under the GNU General Public License version 3
(GPLv3), see [COPYING](./COPYING) for the details.
- By contributing to this repository, you agree that your contributions are
licensed under the same terms as the project.
- Only submit code and content that you are legally allowed to contribute
(your own work or work you have the right to relicense under GPLv3).
- Never submit AI-written code into OpenFOAM&reg; verbatim. The safest protocol
is to write all the code as your own work, and use AI tools to review and
improve the code in terms of various metrics.

If your employer or funding organisation has specific requirements around
licensing, ensure you have their ***official*** approval before submitting
contributions.

## Style Guide

### Git Commit Messages

#### Commit Title

- In the title, start your commit message with one of the tags below - all in
capitals:
    - `BUG`: bug fixes for reported issues
    - `DOC`: new or improved code documentation
    - `COMP`: new or improved code related to compiler behaviour and compilation processes
    - `CONFIG`: codes related to software configuration, e.g. `config.sh`
    - `DEFEATURE`: codes or commits that need to be reverted
    - `SUBMODULE`: codes related to the [`modules`](https://gitlab.com/openfoam/core/openfoam/-/tree/master/modules) or [`plugins`](https://gitlab.com/openfoam/core/openfoam/-/tree/master/plugins)
    - `STYLE`: new or improved style changes, e.g. removing trailing blank lines
    - `TUT`: any changes to the [`tutorials`](https://gitlab.com/openfoam/core/openfoam/-/tree/master/tutorials)
    - `ENH`: new or improved code for the remaining context
- Optionally, provide the context of the commit message. For example, if the
changes are related to the [`functionObjects`](https://gitlab.com/openfoam/core/openfoam/-/tree/master/src/functionObjects), continue the commit as such:
```git
ENH: functionObjects: ...
```
- Following `:`, use lowercase letters unless a specific word should be used
- Use imperative clauses: e.g. use `add func ...` instead of `adds func ...` or `added func ...`
- Limit the title message to 72 characters, preferably around 50 characters
- If applicable, crosslink the commit with the relevant issue after the title:
e.g. `... (fixes #1234)` or `... (#1234)` - see [GitLab Doc](https://docs.gitlab.com/user/project/issues/crosslinking_issues/#from-commit-messages) for the details
- No end punctuation

#### Commit Body

- Optional - you do not need to add more text if the title is sufficient
  - If still necessary, explain what changed and why
  - If applicable, note what needs to be done further
- Always leave the second line blank
- Wrap the body message to 72 characters
- Use imperative clauses
- Use hypens for the bullet points, if needed

#### Commit Authorship

- Use your real name - no pseudonyms or anonymous contributions
- Sign your work - the sign-off is a simple line at the end of the explanation
for the commit. Your signature certifies that you wrote the patch or otherwise
have the right to pass it on as an open-source patch.
  - Please just add a line to your commit message:
```git
Signed-off-by: Joe Smith <joe.smith@email.com>
```
- If the commit belongs to multiple developers, consider adding the co-authors
at the end of the commit body, e.g.:
```git
Co-authored-by: name <additional-dev-1@example.com>
Co-authored-by: name <additional-dev-2@example.com>
```

### Code Guidelines

Please follow the following incomplete style guides for various aspects of the
OpenFOAM&reg; code:

- [Code development](https://gitlab.com/openfoam/core/openfoam/-/wikis/coding/git-workflow):
Suggestions for git-based workflows
- [Coding patterns](https://gitlab.com/openfoam/core/openfoam/-/wikis/coding/patterns/patterns):
Frequently encountered OpenFOAM&reg; idioms
- [File naming](https://gitlab.com/openfoam/core/openfoam/-/wikis/coding/style/filenames):
Naming conventions used in OpenFOAM&reg;
- [Coding style](https://gitlab.com/openfoam/core/openfoam/-/wikis/coding/style/style): Coding style in OpenFOAM&reg;
- [Coding scripts](https://gitlab.com/openfoam/core/openfoam/-/wikis/coding/scripts/scripts): General coding scripts for OpenFOAM&reg;

## Code of Conduct

We encourage a positive and collaborative environment.
Please adhere to our [Code of Conduct](./CODE_OF_CONDUCT.md)
when participating in this repository.

## Contact

Please do not hesitate to contact us via the [Contact Us](https://www.openfoam.com/contact-us) online form
if you have any feedback outside of the contribution scope.

## Acknowledgements

We appreciate the efforts of the entire habitat of OpenFOAM&reg; users in
[contributing](./CONTRIBUTORS.md) to the improvement and evolution of this
powerful CFD tool.

Thank you again for your interest and contributions to the OpenFOAM&reg; software!

<!----------------------------------------------------------------------------->
