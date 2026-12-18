# FreeSewing Sandy skirt pattern editing and SVG export

Change the waist or length of a FreeSewing Sandy skirt. Compare the waistband attachment with the skirt stitching line in the exported SVG and JSON.

## Can a taller waistband keep the same skirt length?

40 mm band and 475 mm panel. 50 mm band and 465 mm panel, still 515 mm in total. This example uses synthetic inputs.

[pattern.svg](examples/verified/garment/sample/before/pattern.svg) · [pattern.svg](examples/verified/garment/sample/after/pattern.svg) · [How to measure the stitching line and reject a stale pattern](https://github.com/agent-domain-platforms/agent-domain-platforms/tree/skills-v0.1.5/examples/decisions/garment) · [Check results](examples/verified/garment/sample/workflow-result.json) · [How it works](examples/verified/garment/README.md)

Change a Sandy waistband to 40 or 50 mm while preserving waist and total length. Check three explicit sizes together before exporting a pattern set.

agent-domain-garment 0.1.0-alpha.5 is an experimental alpha. This source distribution is maintained from the [Agent Domain Platforms monorepo](https://github.com/agent-domain-platforms/agent-domain-platforms) and uses the same package and public release archives.

[Input limits and commands](packages/garment/README.md) · [Agent guide](skills/freesewing-sandy-pattern/SKILL.md) · [Machine-readable index](capabilities.json)

## Check your inputs

Use [first-check.json](first-check.json) to compare your files with this version's supported inputs.
The [online guide](https://agent-domain-platforms.github.io/agent-domain-platforms/tasks/garment/#your-files) also links to the release and examples.
Before opening files, run the version check in the JSON guide. Stop if
`/result/package/version` is missing or differs from
`0.1.0-alpha.5`.

For a local trial, start with these synthetic source files. Source digests in the JSON guide cover the
originals. Use fresh copies and review all conditions before running each command.

- [examples/sandy.json](packages/garment/examples/sandy.json) → my-sandy.json. In a checkout, copy examples/sandy.json. In a consumer npm project, copy node_modules/agent-domain-garment/examples/sandy.json instead. Run the offline npm commands in the project with the installed package.

## Check the example offline

Use Python 3.12 at the root of this checkout. These commands show requirements and compare the bundled files with the saved receipt. They need no package installation.

```sh
python tools/try_workflow.py garment --plan
python tools/try_workflow.py garment --verify examples/verified/garment/sample
```

### Repeat the workflow with the release archive

Install Node.js 22+ and npm first. Use a fresh output directory. The run downloads and checks the archive, installs dependencies temporarily and writes local files. It uploads nothing.

```sh
python tools/try_workflow.py garment --out trial-garment
python tools/try_workflow.py garment --verify trial-garment
python tools/try_workflow.py garment --summary trial-garment
```

The summary checks the bundled run locally. It leaves out personal paths and file contents. You can [report an outcome or a blocker](https://github.com/agent-domain-platforms/agent-domain-platforms/issues/new?template=workflow.yml). Reports are public. Omit private files, paths and personal details. Agents need user permission to post.

## Existing-tool integration example

[Direct FreeSewing Sandy regeneration and SVG comparison](https://agent-domain-platforms.github.io/agent-domain-platforms/integrations/freesewing-sandy/) provides runnable source, tested versions and explicit interoperability limits. The maintainers publish the [example source](https://github.com/agent-domain-platforms/agent-domain-platforms/tree/main/integrations/freesewing-sandy) separately from this release snapshot.

## Supported inputs

- Complete sandy-straight-v1 JSON settings in millimeters with natural waist, straight waistband and one half-circle skirt panel without gathering
- Intact schema-1 JSON project state produced by agent-domain-garment, including saved revisions, candidates, artifacts, validations and receipts
- Supported waistband settings or a complete table of three Sandy sizes in millimetres

## Compose operations

- Check the physical scale of a Sandy SVG against its reference rectangle.
- Experimental. Change waist and waist-to-floor measurements together in a single candidate.
- Change a Sandy waistband to 40 or 50 mm while preserving waist and total length.
- Experimental — Check three explicit sizes together before exporting a pattern set.
- Adjust the natural waist and waist-to-floor measurements in one project, validating and committing each change.
- Reopen saved state, change the seam allowance between 0 mm and 10 mm, check the geometry and export the revision.

The [CLI reference and worked examples](packages/garment/README.md) show how to pass state, validation, artifact and operation references between commands. The [capability contract](packages/garment/capability.json) defines the exact request and response fields. The [platform overview](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/97a2e0eb0d74e0ac1db9382f36e0e327d1e75ee8/docs/platforms/garment.md) describes release verification.

### Choose another workflow in these cases

- Non-mm units, missing or extra settings/measurement fields, or nonfinite numeric values.
- Measurements outside inclusive mm ranges: waist 400-1600, hips 400-2000, waistToFloor 900-1200, waistToHips 100-400.
- Seam allowance other than 0 or 10 mm, overlap ratio other than 0 or 0.03, or a profile other than sandy-straight-v1.
- Automatic size inference, unrestricted grading rules or arbitrary waistband heights
- Raw CAD, PDF, SVG or .val import/conversion; arbitrary garment fitting, cloth simulation or physical fit guarantees.
- A manifest supplied as resumable state, damaged state, stale evidence, or mismatched revision/candidate references.

## Install a verified release

The archive requires Node.js 22+. Source tests use pnpm 11.25.0 and Node.js 22.13+.

Download the npm archive listed below. Check its SHA-256 against the [published checksums](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.10/SHA256SUMS) and [release manifest](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.10/release-manifest.json). Run these commands in an npm consumer project. Adjust the archive path to match its download location.

```sh
npm install --no-audit --no-fund ./agent-domain-garment-0.1.0-alpha.5.tgz
npm exec --offline -- adp-garment capability
```

| Archive | SHA-256 |
| --- | --- |
| [agent-domain-garment-0.1.0-alpha.5.tgz](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.10/agent-domain-garment-0.1.0-alpha.5.tgz) | `e8f2de63226641d7d30febf693a0337e99db2ab0300c57ca26234988d0f521e6` |

[Canonical release](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/tag/v0.1.0-alpha.10)

## Test this checkout

The archive requires Node.js 22+. Source tests use pnpm 11.25.0 and Node.js 22.13+. Start at the root of the checkout.

```sh
cd packages/garment
pnpm install --frozen-lockfile
pnpm test
```

See the [package README](packages/garment/README.md) for setup and the [domain index](capabilities.json) for machine-readable release information.

## Source and contributions

Package code, capability data, tests and fixtures come from the tagged release. The [reviewed setup guide](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/19b845fbe2f8b7c17875456193a65ed743322352/packages/garment/README.md) may contain later documentation fixes. Contribute changes to the [canonical monorepo](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/CONTRIBUTING.md) under packages/garment. The [source manifest](source-manifest.json) records source commits and file digests. To regenerate, use the recorded version of the [generator](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/tools/build_domain_distributions.py) in a canonical checkout with the referenced tags and run the following from its root. Replace new-output-directory with a path that does not exist.

```sh
python tools/build_domain_distributions.py --domain garment --output new-output-directory
```

The generated checkout is under garment-patterns in the output directory. Generation uses local Git objects.

[Apache-2.0 license](LICENSE) · [Package third-party notices](packages/garment/THIRD_PARTY_NOTICES.md)
