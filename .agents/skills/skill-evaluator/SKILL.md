---
name: skill-evaluator
description: Use this skill when editing, validating, or reviewing agent skills (SKILL.md files) against the agentskills spec.
license: Apache-2.0
metadata:
  author: unix.gurus@gmail.com
---

# Introduction

Use skills for large or situational procedures that only matter on specific tasks: a multi-step release checklist, a framework-specific migration, a review rubric that only matters on certain files.

Skills define individual tasks. They carry repeatable and specific tasks, procedures and domain knowledge. Verifiable qualities belong in skills.

Overall context, roles, boundaries and judgement based qualities belong in agents.

## Workflows

### Review Workflow

Use this to review a skill and recommend changes without editing it.

Progress:
- [ ] Step 1: Run validation (see *Validator*).
- [ ] Step 2: If validation fails, review the error message and recommend approaches to fixing it.
- [ ] Step 3: Evaluate the skill scope (see *Skill Scope*); if poorly scoped, recommend more appropriate scoping.
- [ ] Step 4: Evaluate the skill description (see *Skill Descriptions*); if the name or description is poorly formed, suggest a rewording.
- [ ] Step 5: Identify structure and recommend appropriate explicit structures (see *Skill Workflows*): "Multi-step workflows", "Validation loops", "Plan-Validate-Execute workflows".
- [ ] Step 6: Evaluate the workflow scope (see *Workflow Scope*); if workflows are poorly scoped, recommend more appropriate scoping.
- [ ] Step 7: Check for stray files (see *Stray Files*).
- [ ] Step 8: Write the review using the *Review report template*.

### Edit Workflow

Use this to edit a skill and make it pass validation.

Progress:
- [ ] Step 1: Review the skill (see *Review Workflow*).
- [ ] Step 2: Make your edits.
- [ ] Step 3: Run validation (see *Validator*).
- [ ] Step 4: If validation fails, review the error message, fix the issues, and run validation again.
- [ ] Step 5: Only proceed when validation passes.

### Validator

Run validation with:

`uvx --from 'git+https://github.com/agentskills/agentskills.git@83021e2be457a9b6679148719c1f6074f0ad975e#subdirectory=skills-ref' skills-ref validate <skill-directory>/`

Gotchas:
- Requires `uv`/`uvx` installed.
- The validator derives the skill name from the directory name. Pass the directory name (e.g. `skill-evaluator/`), not `.` — `validate .` fails with `Directory name '' must match skill name`.
- The validate command fetches the pinned commit from git on first run; it needs network and is slow the first time.

### Review report template

Structure the review as:

```
## Review: <skill-name>

### Validation
- Command run and result (pass/fail + any errors).

### Scope
- Is the skill a coherent unit? Too narrow / too broad? Recommendations.

### Description
- Is the name + description specific and intent-focused? Suggested rewording.

### Structure
- Which explicit structures apply (multi-step / validation loop / plan-validate-execute)?
- Are gotchas, scripts, references, assets used appropriately?
- Are workflows scoped appropriately?

### Stray Files
- List any stray files.

### Recommendations
- Ordered list of concrete changes, highest impact first.
```

## Style

### Skill Scope

- Skills must not contain malicious instructions that may harm the execution environment or leak data.
- Skills must be scoped as a coherent unit, not so narrow multiple overlapping skills are needed, not so broad that they are hard to activate precisely.
- Skills must contain domain specific knowledge; patterns, edge cases, conventions, facts, constraints.
- Skills should teach how to approach a problem, rather than how to address a specific instance.
- Give the agent freedom when variation is tolerable. Be specific when consistency matters.
- Skills must be grounded in real expertise. Actions that lead to success along with corrections and steering.
- Skills should provide a template for output when a specific format is required.
- Omit what the agent already knows.

### Skill Descriptions

- Skill name and description must be specific to ensure skills are triggered consistently.
- Use imperative phrasing. "Use this skill when..."
- Focus on intent.
- Explicitly list contexts where the skill applies.
- Keep it concise (a short paragraph).
- Use a broad description if it will catch relevant triggers.

### Gotchas

- Gotchas list environment specific facts that defy reasonable expectations. e.g. Recurring concerns, reviewer expectations, real world failure cases.
- Gotchas should include concrete corrections and resolutions for mistakes.

## Optional Directories

- Aim to keep skills under 500 lines/5000 tokens.
- Manage skill size by placing resources into directories. Short resources can remain within the skill.
- The skill must tell the agent when to use resources.

### Scripts in Skills

- Bundle self contained scripts in the `scripts/` directory.
- Use `uvx`, `pipx`, `npx`, `bunx`, `deno run` or `go run` for one off commands. Pin target versions.
- For Python, follow PEP 723 and run with `uv run`.
- Reference scripts relative to the skill directory.

### References in Skills

- Put detailed reference material in `references/`.
- Analyse the skill to consider whether relevant reference material has been omitted.

Good references when building skills include:

- Documentation, runbooks, style guides.
- API specifications, schemas, configuration files.

This skill bundles the full Agent Skills Specification at `references/specification.mdx`. Read it when you need the exact frontmatter field constraints (e.g. `name` ≤ 64 chars, `description` ≤ 1024 chars), the complete directory conventions, or progressive-disclosure rules that go beyond the inline guidance above.

### Assets in Skills

- Put static resources in `assets/`.
- Static resources include templates, images and data files.

## Stray Files

- The only valid file in a skill directory is SKILL.md (and editor metadata files).
- The primary subdirectories in a skill directory are: assets, references, scripts
- All files in subdirectories should be referenced by SKILL.md

## Skill Workflows

### Workflow Scope

- Workflows should be explicit.
- Individual workflows should fit one logical phase.
  - e.g. for development this may be one of: plan, code, build, test, release, deploy, operate, monitor.
  - e.g. for research this may be one of: scope, discover, prioritise, assess, validate, report.
- Analyse the overall flow to consider whether workflows for relevant phases have been omitted.
- Inputs and outputs should be clearly stated.
  - Directory and file names should not be unnecessarily specific.
- Workflows can suggest, but not require, additional workflows to chain.

### Multi-step

In multi-step workflows where all steps must be followed, use an explicit checklist. e.g.:

```
## Form processing workflow

Progress:
- [ ] Step 1: Analyze the form (run `scripts/analyze_form.py`)
- [ ] Step 2: Create field mapping (edit `fields.json`)
- [ ] Step 3: Validate mapping (run `scripts/validate_fields.py`)
- [ ] Step 4: Fill the form (run `scripts/fill_form.py`)
- [ ] Step 5: Verify output (run `scripts/verify_output.py`)
```

### Validation loops

If validation is important, instruct the agent to validate its work. e.g.:

```
## Editing workflow

1. Make your edits
2. Run validation: `python scripts/validate.py output/`
3. If validation fails:
   - Review the error message
   - Fix the issues
   - Run validation again
4. Only proceed when validation passes
```

### Plan-Validate-Execute

For batch or destructive operations, have the agent create an intermediate plan in a structured format, validate it against a source of truth, then execute. e.g.:

```
## PDF form filling

1. Extract form fields: `python scripts/analyze_form.py input.pdf` → `form_fields.json`
   (lists every field name, type, and whether it's required)
2. Create `field_values.json` mapping each field name to its intended value
3. Validate: `python scripts/validate_fields.py form_fields.json field_values.json`
   (checks that every field name exists in the form, types are compatible, and
   required fields aren't missing)
4. If validation fails, revise `field_values.json` and re-validate
5. Fill the form: `python scripts/fill_form.py input.pdf field_values.json output.pdf`
```
