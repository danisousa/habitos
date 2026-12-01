---
name: learn-from-pr
description: Implement an issue while the owner learns Rust from it, from design to merge.
argument-hint: "<issue number>"
disable-model-invocation: true
---

Implement the issue the user names as a **lesson-bearing PR**: the owner, a Rust beginner, makes the design decisions, reviews the diff before any automated review, and learns what the PR introduces before it merges. The teaching state lives in the learning workspace `../habitos-learning/` (read its `MISSION.md`, `NOTES.md` and `learning-records/` first). Where this skill and `implement` or `teach` conflict, this skill wins.

Speak Spanish to the user; code, commits and the PR stay in English. Explain every Rust construct you put in front of the user in plain words the first time it appears, and anchor it to a path and symbol in this repo.

## 1. Re-anchor

Read `.agents/skills/implement/SKILL.md` and run its **Re-anchor** section. Done when every anchor of the issue resolves on the current tree.

## 2. Guided design

Put each design decision the issue leaves open to the user, one at a time: the types and their names, the module each piece lives in, the seams `tdd` will test, and the names of the behaviours the tests cover. For each one give the options, what each means in Rust and for the design principle at stake, and your recommendation. Wait for the answer before the next. Done when the plan for `implement`'s **Build** section is made entirely of the user's answers.

## 3. Build

Run `implement`'s **Build** section with that plan, writing the rustdoc `AGENTS.md` requires on everything new. Commit to the branch and stop there: the code review comes after the user's own.

Read `NOTES.md` for the PRs since the last **hand change**. When this is the second or third PR without one, pick a change of a few lines that exercises what this PR introduced (a rename, moving a function, a new test case), and guide the user through it: say what to change and why, let them type it, then have them run `cargo test` and `cargo clippy`. Done when both pass and the change is committed.

## 4. Owner review, then code review

Ask the user for their verdict on the diff (`git diff main...HEAD`) with their own arguments, before you say anything about its quality. Record it verbatim.

Then read `.agents/skills/code-review/SKILL.md` and follow it against `main`. Present the findings next to the user's verdict in three groups: seen by both, seen only by the review, seen only by the user. Fixes land as new commits.

## 5. Lesson, in another session

Decide the lesson type: an **HTML lesson** when the PR introduces a Rust concept absent from the workspace's reference glossary, a **recall quiz** in chat when everything in it is already there.

Read `.agents/skills/handoff/SKILL.md` and follow it, focused on teaching this PR: the lesson type, the branch and diff command, the concepts to cover, the user's verdict and the gaps step 4 exposed. Its suggested skill is `teach`, and the next session must also update the annotated walkthrough in `reference/` of every file the PR touched, and write the learning record. Tell the user the handoff path and to run `/skill:teach` there.

Stop until the user confirms the lesson is done. Done when a learning record newer than the start of this run exists in `../habitos-learning/learning-records/`. If the lesson changed the user's mind about the PR, return to step 4's fixes before going on.

## 6. Merge

Update `NOTES.md`: this PR, whether it had a hand change, and the count of PRs since the last **checkpoint**. Ask before pushing, opening the PR and merging it.

## Checkpoint

When the count reaches 4, or the user closes phase 0, run a checkpoint after the merge: read `.agents/skills/grilling/SKILL.md` and grill the user on real code against criteria 1–5 of `MISSION.md`. Write a learning record with which criteria held. A criterion that did not hold gets reinforcement lessons through `teach`. When every criterion has held and the user has written the final ADR (criterion 6), record in `MISSION.md` that learning mode is over.
