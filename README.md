# ChildOfBerth

[配布ZIPをダウンロード](./ChildOfBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Migrate Blender Child Of attachments from legacy helper objects to a compact target rig while preserving protected world transforms.**

Replacing the target of a Child Of constraint can cause a prop to jump, even without changing its animation channels. An inverse correction fitted at one frame can fail elsewhere. ChildOfBerth uses exact affine matrices to compute the single constant inverse required by each allowed target at every protected frame, rejects inconsistent targets, and chooses a minimum-cost assignment under target/recipe budgets.

The native bridge checks a source BLEND against the declared snapshots, changes only selected Child Of target/inverse fields, saves a new BLEND, reopens it, verifies basis/target/world matrices, listed mesh vertex/edge/face data and animation key signatures. Original file remains byte-identical. Old helper objects remain in the derivative; only selected references migrate. No general scene-side-effect or continuous animation assurance.

## Quick start

Python 3.10+ standard library. Installed compatible Blender for native steps (tested Linux Blender 4.3.2, background mode with autoexec disabled). ReportLab only for rebuilding overview. Offline.

    python3 child_of.py examples/rig.json plan.json
    python3 blender_bridge.py source examples/rig.json old-rig.blend
    python3 blender_bridge.py apply examples/rig.json plan.json old-rig.blend new-rig.blend

Open the old/new BLEND in Blender, inspect Child Of target and inverse, compare sampled frames. Ready-made files in proof/native: rig-before.blend, rig-after.blend, scaled-before/after.blend. Native fixture uses simple synthetic orientation markers. No external media.

For a supported existing local BLEND, provide the exact snapshot JSON and chosen named objects (Target_ID and Owner_ID). Use apply to a new filename; source is checked at all declared frames. This is a bounded migration tool, not automatic general .blend discovery. Record target world poses and owner basis plus original inverse according to schema. Full actual frames protected by default when fidelity desired; explicitly list any sampled frames allowed to drift. Retaining previous helper objects avoids unapproved deletion.

### Schema

- schema child-of-1. frames: 1–16 unique ascending integers 1–250.
- targets: 1–12 items, unique ASCII id, track (one pose per frame).
- owners: 1–8 items, id, basis (one pose per frame), old_target, old_inverse (constant pose), allow (1–6 unique permitted target IDs), protected (nonempty subset of frames), lock_inverse (Boolean), weight (integer 1–1000 for allowed drift).
- max_targets / max_recipes = positive budgets within target/owner counts; declared Cartesian product <=262,144.
- pose: axes = signed local XYZ axes expressed as ±1,±2,±3 in world coordinates, positive determinant required; scale_pow2 = 3 integers -1/0/1 (scales 1/2,1,2); quarter_t = 3 integers in -128..128 (world translation quarter units). Example identity: {"axes":[1,2,3],"scale_pow2":[0,0,0],"quarter_t":[0,0,0]}. New inverse may contain other exact dyadic fractions, returned as 4×4 rational strings.

For each owner and target, derive the unique required inverse from first protected frame, check all protected world matrices, enforce inverse lock. Recipe = target ID plus full inverse matrix. Choose among feasible assignments, minimizing lexicographically: distinct targets, distinct recipes, sum weighted L1 displacement of transformed local origin and three unit-axis points across all declared frames, count changed inverse matrices, count target changes, target IDs in owner order. Budget excess diagnosis only; not exportable.

Output: candidate acceptance/rejection, first incompatible frame or locked-inverse witness, count tested/feasible, chosen exact inverse, all before/after world matrices, point drift and max coordinate difference per sample. Infeasible exit 3 (no candidate or budget); input/native mismatch exit 2. Stale/tampered plans and existing output paths rejected. Target-count refers to referenced targets of selected owners, not all scene objects.

### Example

Six attachments originally refer to three legacy targets with three inverse recipes. Chosen two new targets / two recipes, 22 protected owner-frame matrices exact. Two explicitly unprotected frame-7 records have maximum coordinate difference 1; weighted unit-point L1 drift 56. Scaled fixture has nine protected owner-frame records, nonuniform scales and derived inverse rotations/scales; one target / two recipes, zero drift. Budget/no-target fixtures refuse export.

### Scope and limits

Object-level only, unparented named targets and owners, exactly one full-channel Child Of per owner, World/World, influence 1, no mute/pending inverse, no bone subtarget or target constraints, no NLA/drivers/delta transforms, quaternion mode. Declared target and owner basis poses limited to proper signed permutation rotation, positive dyadic scales, quarter-unit translations. Real Blender floating validation uses absolute element tolerance 0.00025 and protected before/after tolerance 0.0005; measured errors much smaller. Model equality exact. Native mesh and listed animation curve keyframe signatures checked; other geometry dependencies, arbitrary modifiers, unrelated objects or rigs, constraints between frames, arbitrary scales/rotations/shear, multiple constraints, partial influence, deformation, bones, external deps and Blender versions not certified. Saved frame can change to first declared frame. No source file overwrite.

### Distinction and sources

This solves static inverse rebase under sampled *full affine* motion and budgets for referenced target and inverse recipe sets. Different from RotationMixBerth (Copy Rotation orientation), FollowerDatum (Copy Location), OriginWeft (mesh origin), PoseBranch (parent forest), and NlaWindowDock (timeline trims). Blender has native Set Inverse for local interaction; this tool tests multi-frame consistency and shared candidate choices. No novelty/demand claim.

- [Blender manual (3.6): Child Of](https://docs.blender.org/manual/en/3.6/animation/constraints/relationship/child_of.html)
- [Blender 4.3 Python API: ChildOfConstraint](https://docs.blender.org/api/4.3/bpy.types.ChildOfConstraint.html)
- [Blender 4.3.2 public constraint implementation](https://github.com/blender/blender/blob/v4.3.2/source/blender/blenkernel/intern/constraint.cc)

See METHODS.md, VERIFICATION.md, README.ja.md. MIT.
