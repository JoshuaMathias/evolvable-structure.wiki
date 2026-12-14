# ESOI: Evolvable Structure that Optimizes Intent

ESOI is a way to make sure what you intend actually happens, and keeps getting better. You put your intent into words
as a few short kinds of specification (the problem, the ideal you want, the solution, the ways of doing it, and how to measure
them), try more than one way, and let a measurement pick the best. The structure stays steady while the ways of doing
things improve, and it changes with you when your intent does.

Both AI and humans tend to not be very good at applying structure. With ESOI, AI and humans complement each other in a way that keeps getting better over time.

It works for any conscious intention with more than one way to serve it: a product, code, a course, a coaching program,
a team process, or a personal schedule. See [What ESOI is](What-ESOI-is).

![ESOI at a glance: an intent holds a problem, an ideal, a solution, its implementations and the metric that picks the best one](https://github.com/JoshuaMathias/evolvable-structure/raw/main/docs/assets/esoi-structure.svg)

## Tutorials

Learn by doing; each one ends with something working.

- [Assemble a solution and get its environment ready](Assemble-a-solution-and-get-its-environment-ready): declare what an arm needs, see what
  is missing, generate the `.env` template and the install script.

## How-to guides

Steps for a task you already know you want to do.

- [Apply ESOI by hand](Apply-ESOI-by-hand): a first pass in about an hour, with no tools.
- [Apply ESOI with the Python tools](Apply-ESOI-with-the-Python-tools)
- [Measure structure quality](Measure-structure-quality): `esoi structure-quality` at stage one and two, comparing two structures, how to read the report, the rules S54 to S59, and tightening budgets.
- [Migrate to intents](Migrate-a-two-level-layout-to-intents): from the two-level overall layout.
- [Migrate from esoi 0.3 to 0.4](Migrate-a-program-from-esoi-03-to-04): the public API, the commands and where every module went.
- [Install the skill](Install-the-skill): give an AI agent the principles.
- [Search specifications and items together](Search-specifications-and-items-together)
- [Use public evidence](Use-public-evidence-beside-your-own-results)
- [Search like a small review](Search-like-a-small-review): the question and protocol first, counted screening, graded items, the decision per candidate, what it changed, and a refresh date; sized to the decision.
- [Run an experiment](Run-an-experiment): scope the exploration, run investigations inside it, record what was learned and what it changed.
- [Declare a solution's interface and call it with one function](Declare-a-solutions-interface-and-call-it-with-one-function): kind, entry, example, `run(id, input)`, the outcomes, the opt-in checks.
- [Assemble the parts of a program by name](Assemble-the-parts-of-a-program-by-name): resolve, build in dependency order, fail early.
- [Adopt a solution from a library](Adopt-a-solution-from-a-library): refer to a library's solution instead of copying its specifications (rule S53).
- [Declare what an implementation needs from its environment](Declare-what-an-implementation-needs-from-its-environment): variables, API keys, packages, binaries, services; generate the `.env` template and install script.
- [Install only what your solutions need](Install-only-what-your-solutions-need): the closure, the plan, the resolution ladder, coherence in CI.
- [Build on another package's defaults and say why you differ](Build-on-another-packages-defaults-and-say-why-you-differ): a parent's defaults, one `explain`, reasons for each override, rule S35.
- [Pin selections for production and update on your schedule](Pin-selections-for-production-and-update-on-your-schedule): when pip pinning is enough, when a lock helps, `esoi lock` and its diff.
- [Follow a parent repository's selections](Follow-a-parent-repositorys-selections): `esoi follow` judges the parent's current arm on your own metric and says whether to adopt, keep or drop an override.
- [Iterate on an LLM arm without repeating model calls](Iterate-on-an-LLM-arm-without-repeating-model-calls): record model calls in a cassette, replay unchanged prompts for free, prove a variant costs nothing with `--cassette-only`.
- [Keep a consumer current with an AI agent](Keep-a-consumer-current-with-an-AI-agent): run `esoi lock --status` on a schedule, resolve blockers, apply, verify.
- [Keep a metric's value before and after a piece of work](Keep-a-metrics-value-before-and-after-a-piece-of-work): find the slice of the specification, read the metric twice, keep the rows.
- [Fit public benchmarks into one generic metric](Fit-public-benchmarks-into-one-generic-metric): define the metric by what matters, add one adapter per benchmark, fix each share before scoring, reuse public results for public arms.
- [Write a cascade that stays one number](Write-a-cascade-that-stays-one-number): one balanced score at every stage, kinds of cases as case sources, floors marked, then `esoi check --findings`.
- [Learn from a correction](Learn-from-a-correction): keep the before and after of an owner's change, name examples, and show both to the next writer.
- [Measure an implementation per circumstance](Measure-an-implementation-per-circumstance): circumstances, variants, slice rows, and how to read a slice verdict as a proposal.
- [Keep specifications beside the code](Keep-specifications-beside-the-code): put each solution's specifications in the folder that holds its code, with a generated README in each.
- [Run the check in continuous integration](Run-the-check-in-continuous-integration-an-example): an example workflow to copy if you want the tests, the check and the hygiene scan on every push.
- [Generate the README of every intent folder](Generate-the-README-of-every-intent-folder): write a page per intent folder that shows what it is, how its parts fit and where to go next.
- [Write problems and ideals that hold up](Write-problems-and-ideals-that-hold-up): a problem true today in plain words, an ideal as the state you want and not a solution; rules S51 and S52.
- [Admit a technology that does not fit the structure](Admit-a-technology-that-does-not-fit-the-structure): the decision steps, what a specification change may touch, three worked examples, `esoi admit`.
- [Edit specifications on a page](Edit-specifications-on-a-page): find a specification by id, change a field in `SPECS.md` on GitHub or in an editor, apply it, settle a conflict, add a specification.
- [Keep an intent's specifications in step with a remote copy](Keep-an-intents-specifications-in-step-with-a-remote-copy): write an adapter, configure it, check the status, pull, push and sync.
- [Generate the wiki from the docs](Generate-the-wiki-from-the-docs): check the four categories and publish a wiki that cannot drift.
- [Choose when a result is stale](Choose-when-a-result-is-stale): which staleness rule a metric uses, and what each one calls stale.
- [Gate work by tier](Gate-work-by-tier): hold a piece of work to the tier its metric names before it counts as done.
- [Give each solution its own consideration](Give-each-solution-its-own-consideration): a prompt per solution, formed from its network of specifications.
- [Navigate standards by risk tag](Navigate-standards-by-risk-tag): print only the rules that apply to a task or a file.

## Explanation

Why it is built this way. Start with the idea, then the pieces.

- [What ESOI is](What-ESOI-is): the idea in five minutes.
- [The ESOI steps](The-ESOI-steps): what to do, in order, from your purpose to choosing by a
  measurement.
- [The order of building with structure](The-order-of-building-with-structure): hierarchy and visions, then interfaces with the paragraph, diagram, metrics, which implementations to build, implementing, running metrics, and the loop of improvement.
- [Extend before adding a solution](Extend-before-adding-a-solution): cases, metric stages, arms and flow steps first; the three-part test for a genuinely missing solution.
- [Intents and the five specification types](Intents-and-the-five-specification-types): an intent as the container; problems, ideals,
  solutions, implementations and metrics.
- [How the specifications connect](How-the-specifications-connect)
- [ESOI in Quest](ESOI-in-Quest): how a quest maps to an intent, why tasks stay in Quest, and how the two are kept in step.
- [Edit the specifications where you work](Edit-the-specifications-where-you-work): where the specifications are, editing `SPECS.md` on GitHub, what `esoi specs apply` and `esoi check` then do, and keeping a copy in another system in step.
- [A problem says what is true; an ideal says the state you want](A-problem-says-what-is-true-an-ideal-says-the-state-you-want): no overstated absolutes or strawmen in problems; absolutes belong in ideals, which describe a state, never a means.
- [Intents and sub-intents](Intents-and-sub-intents): the hierarchy, and the legacy two-level layout.
- [When to create a sub-intent](When-to-create-a-sub-intent)
- [Why a new technology needs a decision, not a slot](Why-a-new-technology-needs-a-decision): what differs, in which of how, judged by, where it sits and what is wanted, and why a change is recorded.
- [The local ESOI index](The-local-ESOI-index): where ESOI is applied on a machine.
- [Finding the specifications a new use case needs](Finding-the-specifications-a-new-use-case-needs): the specification index, tiers, and what a system on top adds.
- [One search for specifications and items, written once](One-search-for-specifications-and-items): the stages around the index, with the vector search and judge supplied by the caller.
- [Judge public evidence like a scientist](Judge-public-evidence-like-a-scientist): other people's evals are complementary; one is never enough, a vendor number is a claim.
- [Choosing by metric](Choosing-by-metric)
- [What a metric includes](What-a-metric-includes): the checklist (outcome, cost, time, risk gates, robustness, abstention, freshness, evidence quality, checkable cascade, fixed weights) with nine examples, and three ways to lean on other metrics.
- [A metric must be meaningfully real](A-metric-must-be-meaningfully-real): no scripted stand-ins; creative and limited measures are fine, fake ones are not (rule S31).
- [Code quality is structure quality](Code-quality-is-structure-quality): scope, size, coupling, reuse, flow, surface and behavior as one balanced number, why a shared kernel is not coupling, the gaming moves tested, the history it was checked against, and what the number cannot tell a reviewer (rules S54 to S59).
- [A cascade runs one criterion](A-cascade-runs-one-criterion): every stage's metric is one number, kinds of cases are case sources, floors are marked (rules S41 to S44).
- [The first stage needs no model](The-first-stage-needs-no-model): start a metric's cascade with a free stage that proves the scorer.
- [Declare, call, measure, promote](Declare): the graceful way to declare alternatives in code and let the metric pick.
- [When metrics are run](When-metrics-are-run): when to run each metric and who approves the spend.
- [Depend on other solutions by name](Depend-on-other-solutions-by-name): why one solution needs another by name, not by import.
- [Declare environment needs beside the arm](Declare-environment-needs-beside-the-arm): why an arm states its variables, API keys and packages, and how assembly reports them.
- [Override only what differs, and say why](Override-only-what-differs): why defaults are hierarchical and an override cites its own specifications.
- [Adopting solutions from a library](Adopting-solutions-from-a-library): adopted, specialized and own solutions, and why an application refers to a library's jobs instead of copying them.
- [What belongs in the library and what stays in an application](What-belongs-in-the-ESOI-library-and-what-stays-in-an-application): the test, with a table.
- [Versioning](Versioning): the package version, the skill and template stamp, and the template version a repository records (rule S34).
- [Where each part of esoi lives](Where-each-part-of-esoi-lives): the four containers, the rule for a solution folder, and where each old module went.
- [Applying ESOI beyond code](Applying-ESOI-beyond-code)
- [ESOI applied to AI behaviour](ESOI-applied-to-AI-behaviour)
- [The definitions and principles, in Joshua Mathias's words](The-definitions-and-principles)
- [Where the template came from](Where-the-template-came-from)
- [Related frameworks and designs](Related-frameworks-and-designs)
- [A metric builds on its foundation](A-metric-builds-on-its-foundation): a consumer's metric reuses its library's recorded results and adds only its own cases.
- [Follow the parent, check with your own metric](Follow-the-parent): how a child repository follows its parent's selection and verifies it.
- [Glossary](Glossary): the words ESOI uses, in Joshua's definitions.
- [Why prose is not evidence that code uses a solution](Why-prose-is-not-evidence-that-code-uses-a-solution): what a check may and may not conclude from text.

## Reference

Facts to look up.

- [Requirements: every kind, its fields, and the commands](Requirements): includes `esoi install`.
- [The skill text API](The-skill-text-API): `esoi.skill_text` and `esoi.skill_dir`, the packaged skill read from Python.
- [The lock: file, API, command line and exit codes](The-lock): `esoi lock`, `esoi.runtime.implementation_selection.lock`, the status plan.
- [Scope the role of a solution](Scope-the-role-of-a-solution): purpose, exclusions and who owns them, delegation, the change driver of a container; rules S48 and S49.
- [A solution holds alternatives of one job](A-solution-holds-alternatives-that-do-the-same-job): read the implementation list for purpose and specificity; split by purpose.
- [Start from the flow](Start-from-the-flow): write the flow the coherence paragraph describes, in the medium of the implementation, then what it reaches; rule S50.
- [Names and ids](Names-and-ids): the name leads every generated output, the id is the handle; rule S46.
- [`esoi attest`](esoi-attest): a recorded, reasoned attestation that an arm's changed code did not move its result.
- [Component documents](Component-documents): the `documents` column of components.csv, whose document a file is, rule S1 for it.
- [Knowledge search standard](Knowledge-search-standard): one research standard: every knowledge search as a small systematic review, and trials, observations and interviews, in three sizes; the specification format (`investigations.csv`, `investigation_items.csv`) and the worked example.
- [Experiments in ESOI](Experiments-in-ESOI): an experiment as a specification of an intent's current focused exploration: it directs attention, fixes choices for a trial period, ends in a reevaluation; the fields, how several coexist, how an AI uses it, what to check in a consumer application's own experiment feature.
- [A cascading conditional's fields](A-cascading-conditionals-fields): the template's three parts (the metric's parameters, the value required to move on, other conditions), which field is a setting and which is text, where each is stored, and how it is shown and edited on a SPECS.md page.
- [Specifications beside the code](Specifications-beside-the-code-standard): the layout, the folder kinds, where each specification lives, what is generated and what is measured.
- [The specifications page](The-specifications-page): `SPECS.md`, the format of a field, link and new specification, the hidden comment, the commands `esoi specs where|show|set|edit|pages|apply` and what `esoi check` reports.
- [Artifacts](Artifacts): the one field that says where an implementation exists: code, folder, URL, command or words, with an optional note, and what reads each.
- [Field examples](Field-examples): for each field of a problem, an ideal and a solution, the template's prompt and the author's confirmed example, quoted from the specifications.
- [Milestones and tasks](Milestones-and-tasks): the structured milestones of a solution, `esoi next`, `esoi milestones migrate`, the milestone id a task in another system carries, the check S66.
- [Remote sync](Remote-sync): `esoi remote`, the `[remote]` table, the adapter contract, the state file and the merge rules.
- [The README of an intent folder](The-README-of-an-intent-folder-standard): the layout every generated page follows, and how it is measured.
- [Docs commands](Docs-commands): `esoi docs check` and `esoi docs wiki`.
- [Consideration commands](Consideration-commands): `esoi consider` and its options.
- [Knowledge specifications](Knowledge-specs): one row per piece of knowledge a solution rests on, in `knowledge.csv`.
- [All templates](Templates): what each one is for.
- [Problem](Template-Problem), [Ideal](Template-Ideal), [Solution](Template-Solution),
  [Implementation](Template-Implementation) and [Metric](Template-Metric)
- [Intent](Template-Intent)
- [Intent folder layout](Template-The-intent-folder) and [Solution folder](The-solution-folder-template)
- [Overall solution network](Overall-solution-network-template)
- [Repository standard](Template-The-standard-for-applying-ESOI-in-this-repository)
- [Review sheet layout](Review-sheet-layout)
- [Metric run policy](Template-When-metrics-are-run)

## About these pages

The author's own words (the definitions, the principles and the intent template) are quoted from the
evolvable-structure skill's `SKILL.md` and regenerated whenever it changes, in
[the definitions and principles](The-definitions-and-principles) and [the templates](Templates). To change a
question, change `SKILL.md`, then run `esoi template sync`. The repository's wiki is generated from this folder, so
edit pages here, not on the wiki. Every page sits in exactly one of the four folders (tutorials, how-to, explanation, reference),
following the Diataxis framework; `esoi docs check` enforces it.

---
*Generated from [docs/README.md](https://github.com/JoshuaMathias/evolvable-structure/blob/main/docs/README.md) in the repository. Edit it there: changes made on the wiki are replaced.*
