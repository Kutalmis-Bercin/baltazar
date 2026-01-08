### Pre-checks

- [ ] Please tick the box if all of the following is considered:
  - This is a bug report, not a usage/support/consultancy question.
  - Searched the [issue tracker](https://gitlab.com/openfoam/core/openfoam/-/issues) and did not find a matching report.
  - Checked how the issue is rendered on the platform by using the
`Preview` button at the top panel.
  - Used [GitLab Flavored Markdown](https://docs.gitlab.com/user/markdown/)
  for the issue format.

---

### Summary

<!--
One–two sentences to explain the issue, e.g.

"pimpleFoam crashes with SIGFPE when using PIMPLE + AMI + LTS on v2512."
-->

**Reproducibility:** <!-- e.g. "100% (always)", "about 1 in 10 runs", etc. -->

**Bug type (please check all that apply):**

- [ ] Run-time crash / hanging (SIGSEGV / SIGFPE / abort)
- [ ] Compilation failure
- [ ] Wrong / non-physical results
- [ ] Wrong theoretical approach
- [ ] Performance / scaling issue
- [ ] Documentation issue
- [ ] Tutorial issue
- [ ] Other (describe):

---

### Description

**Expected behavior:** <!-- if applicable -->
<!-- What you expect to happen -->

**Actual behavior:** <!-- if applicable -->
<!-- What actually happens -->

**Relevant error logs, images, and/or data:** <!-- if applicable -->

<!--
- Use fenced code blocks, ```text```, for console output.
- Include only the relevant part of long logs; avoid attaching full logs as files unless this is a must.
-->

**Regression:** <!-- if applicable -->

<!--
Did this issue work in a previous OpenFOAM version or commit?

Example: "Works in v2406 (commit X) but fails in v2512 (commit Y)".
-->

---

### Minimal example case

<!--
Prefer a minimal and self-contained case.

- Attach it as a `.zip`, `.tar.gz` etc., or link to a public repository.
- Remove large/irrelevant data such as post-processing, hidden files etc.
-->

**Case attachment or link:** <!-- e.g. attachment or URL -->

**Based on tutorial (if applicable):** <!-- e.g. "incompressible/simpleFoam/pitzDaily" -->

---

### Steps to reproduce

<!--
Be as precise as possible, ideally something a maintainer can copy‑paste, or can directly execute via a script in one go.

Example:

1. `cd $FOAM_RUN`
2. `cp -r $FOAM_TUTORIALS/incompressible/simpleFoam/pitzDaily .`
3. Used `system/fvOptions` as follows: ...
4. Run `simpleFoam -parallel`.
-->

1. <!-- First step -->
2. <!-- Second step -->
3. <!-- and so on… -->

---

### Environment

- OpenFOAM&reg; version : <!-- e.g. v2512, v2406, develop (SHA) etc. -->
- HEAD commit      : <!-- e.g. `a1a3daca7e` -->
- Installation     : <!-- e.g. Docker image, source build, operating-system build -->
- Operating system : <!-- e.g. openSUSE Leap 15.5, Ubuntu 24.04, RHEL 9 etc. -->
- Compiler         : <!-- e.g. GCC 13.2.0, Clang 15.0.7, ICC, etc. -->
- MPI              : <!-- e.g. OpenMPI 4.1.6, MPICH 4.2.1, system vendor MPI etc. -->
- Options          : <!-- e.g. `linux64GccDPInt32Opt`, custom wmake rules etc. -->
- Hardware info    : <!-- e.g. CPU model, RAM etc. -->
- Batch system (if relevant) : <!-- e.g. SLURM etc. -->

---

### Possible fixes

<!--
- Potential bug fixes or bug-fix ideas.
- Link to the suspected code URL, or file name with line range.
- Patches/commits/merge requests available in other vendors/repositories.
-->

/label ~bug
