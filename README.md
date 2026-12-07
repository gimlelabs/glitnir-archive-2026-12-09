# Glitnir

Glitnir is a VS Code extension for reading and checking Lean notebooks.
A notebook is a `.lean` file with Markdown in `/-! … -/` comments. Open it
in Glitnir to read the explanation alongside the statements and proofs.
Try this in `AddingZero.lean`.

```lean
/-!
# Adding zero

Adding zero leaves a natural number unchanged.
-/

theorem addingZero (n : Nat) : n + 0 = n := by
  rfl
```

[Browse example notebooks](https://notebooks.gimlelabs.com/).

## Install

Glitnir runs in local VS Code on macOS and Linux. It needs Python 3.12 or
newer. To check a notebook, use Lean 4.36.0.

1. Install **Glitnir — Lean Notebooks**. See the [installation steps](https://github.com/gimlelabs/glitnir/blob/main/extension/media/setup.md#install-the-extension).
2. Open a Lean file in a trusted workspace and run **Glitnir: Set Up Environment**.
3. Right-click a `.lean` file and choose **Open in Glitnir**.

The [setup guide](https://github.com/gimlelabs/glitnir/blob/main/extension/media/setup.md)
covers installs, offline setup and Linux requirements.

## Use it

- **Check saved file** runs Lean and records each claim's verdict. Freshness
  tells you separately whether the saved result still applies.
- **Show proof steps** opens the recorded tactic steps and goals for a claim.
- **Explore** follows claim relationships or a notebook's authored walkthrough.

[User guide](https://github.com/gimlelabs/glitnir/blob/main/docs/guide.md) ·
[Notebook authoring](https://github.com/gimlelabs/glitnir/blob/main/skills/glitnir-notebooks/SKILL.md) ·
[Development](https://github.com/gimlelabs/glitnir/blob/main/DEVELOPMENT.md)
