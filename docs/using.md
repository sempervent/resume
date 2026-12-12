# Using the résumé generator

Work from the repository root. [`uv`](https://docs.astral.sh/uv/getting-started/installation/) installs Python 3.12 when you sync. PDF compilation needs `pdflatex` on your PATH, or the Docker image below. A public build does not need `config/private.yaml`.

## First build

```bash
uv sync
uv run career-docs validate
uv run career-docs profiles
uv run career-docs build --all
```

`validate` checks the inventory and exits nonzero when a record is inconsistent. `profiles` lists the six document ids. `build --all` writes one directory per profile under `dist/`.

Open the PDF:

| Profile | PDF |
| --- | --- |
| `data_architect` | `dist/data_architect/resume.pdf` |
| `staff_engineer` | `dist/staff_engineer/resume.pdf` |
| `geospatial_architect` | `dist/geospatial_architect/resume.pdf` |
| `platform_engineer` | `dist/platform_engineer/resume.pdf` |
| `scientific_software` | `dist/scientific_software/resume.pdf` |
| `academic_cv` | `dist/academic_cv/cv.pdf` |

Each directory also contains `.tex`, `.md`, and `.txt` for the same document. `dist/` is gitignored.

`make build` renders only `data_architect`. `make build-all` is the same as `build --all`. `make clean` deletes `dist/`.

Commercial résumés are limited to two pages. The academic CV is not.

## Without a local TeX install

If `pdflatex` is missing, build the image once and render inside it. The image already contains TeX and Poppler. It does not install packages when the container starts.

```bash
docker buildx bake
docker run --rm -v "$PWD/dist:/work/dist" career-docs:local build --all
docker run --rm career-docs:local validate
```

The same inputs render the same document. PDF bytes can still differ across TeX versions.

## One profile, or text only

```bash
uv run career-docs build --profile staff_engineer
uv run career-docs build --profile staff_engineer --skip-pdf
```

`--skip-pdf` writes TeX, Markdown, and plain text and does not run `pdflatex`. Pass either `--profile NAME` or `--all`, not both. `--output` changes the directory. The default is `dist/`.

## Phone and email on a local copy

Public PDFs use the city, region, and links in `data/identity.yaml`. To add a phone number or email on a copy that stays on this machine:

```bash
cp config/private.example.yaml config/private.yaml
uv run career-docs build --profile data_architect --contact
```

Edit `config/private.yaml` before the build. It is gitignored. The file accepts `email` and `phone`. A street-address key is rejected. Omit `--contact` when you want a public PDF. `--contact-file` points at a different YAML file. The default is `config/private.yaml`.

The same `--contact` flag works on `career-docs application`.

## A job-specific packet

Copy `examples/application.example.yaml` to `private/application.yaml`. Change the company, position, and `profile` id. Set `selected_achievements` to ids from `data/achievements.yaml` and `selected_projects` to ids from `data/projects.yaml`. Unknown ids fail the command. Records marked private or restricted are rejected.

Leave `cover_letter.paragraphs` empty to use the built-in letter. That letter is filled from a fixed template and the selected achievement statements. To write your own letter, put the paragraphs in that list. Supplied paragraphs are rendered as written and marked for review. Quote `cover_letter.date` as `YYYY-MM-DD`.

```bash
mkdir -p private
uv run career-docs application \
  --input private/application.yaml \
  --output-dir private/example-company
```

The command writes:

- `resume.tex`, `resume.pdf`, `resume.md`, `resume.txt` (or `cv.*` when the profile is `academic_cv`)
- `cover_letter.tex`, `cover_letter.pdf`, `cover_letter.md`, `cover_letter.txt`
- `manifest.yaml`

`manifest.yaml` lists the achievement and project ids the tool checked, and it flags prose that still needs a human read. The command prints the cover-letter word count. Nothing is submitted anywhere.

An output path inside this repository is refused unless that path is gitignored. `private/` is gitignored. A directory outside the checkout is also accepted.

Real employer names belong in `private/`. The example in `examples/` stays fictional.

## Hand a job description to a model

The generator does not call a model. You can still ask one to draft the application file.

```bash
uv run career-docs export-context --profile data_architect
```

That writes `dist/context/data_architect.md`. The file has no private contact details. Give the model that file, the job description, and `prompts/tailor-resume.md`. Save the YAML it returns under `private/`, then run `career-docs application`.

Use `prompts/generate-cover-letter.md` when you want custom paragraphs. The generator does not fact-check those paragraphs. Read them against the achievement ids before you send the letter.

Other prompts in `prompts/` cover job evaluation, interview preparation, and achievement questions. They are instructions for an external model. Rendering still goes through `career-docs`.

## Change a fact later

Employment dates and titles live in `data/experience.yaml`. Accomplishment sentences live in `data/achievements.yaml`. A profile under `profiles/` only chooses which records appear, and in what order. It does not store its own dates or titles.

1. Edit the employment record and keep its stable `id`.
2. Add or revise the achievement. Put the public wording in `statement`. If the number is in a cited source, record that same figure under `metrics` and cite the source. Leave `metrics` empty when you do not have a source.
3. Point the employment record's `achievement_ids` at those achievements.
4. Select the achievements from the profiles that should show them.
5. Run `uv run career-docs validate` and `uv run career-docs build --all`.

`review_required: true` still renders. Application manifests flag that statement for a human read. `uv run career-docs audit` prints the same validation errors and warnings without writing a PDF.
