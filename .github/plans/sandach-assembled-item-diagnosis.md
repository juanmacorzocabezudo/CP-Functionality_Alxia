# Debug Session: SANDACH flag on assembled items

**Date**: 2026-12-02
**Severity**: Medium
**Status**: Diagnosed

## Issue Summary

Assembled items PT014210 and PI00874 show SANDACH as enabled, although PI00874 currently has no SANDACH-enabled components. The user cannot clear the flag from the item.

## Evidence

- The recipe report reads `RecipeItem.AGRALASandach` directly when adding each row; it displays the stored item value and does not derive or recalculate it from the recipe.
- `AGRALASandachFuncion` finds all BOM parents of the item and calls `AGRALAModificaSandachPadre`.
- `AGRALAModificaSandachPadre` assigns the parent item's SANDACH field directly and modifies the item, with no replenishment-system check and without calling `Validate`.
- The field's `OnValidate` calls the propagation procedure, then raises an error whenever the current item is not replenished by Purchase. This check is not conditional on whether the user is turning SANDACH on or off.

## Root Cause

The restriction applies when a user validates the SANDACH field directly. It does not apply to parent items assigned by propagation: `AGRALAModificaSandachPadre` writes the parent Boolean directly and calls `Modify`, without invoking `Validate`. Therefore an assembled item can correctly become SANDACH through a SANDACH component.

The report displays the current stored Boolean, not its history. Since PI00874's current components are all false, its earlier SANDACH state may be stale after a recipe or item-state change, or it may have been set manually while its replenishment system was Purchase and the system changed later. The source code alone cannot establish which historical path occurred.

The inability to clear the field on an assembled item is consistent with the current validation rule: it rejects any direct change to SANDACH when the replenishment system is not Purchase, regardless of whether the user is turning the field on or off.

## Approved Behavior Change

The user confirmed a localized validation change:

- Purchase items retain their existing ability to enable or disable SANDACH.
- Assembly items can be manually cleared only when no Purchase item with SANDACH exists anywhere in their recipe or subrecipes.
- A stored SANDACH flag on an Assembly component does not itself block clearing.
- Manually enabling SANDACH on non-Purchase items remains prohibited.
- The existing parent propagation remains unchanged.

Validation now occurs before parent propagation. The recipe traversal considers only Item BOM components, uses a visited-item list to terminate circular/shared paths, and reports missing items through the standard record lookup error.

## Verification

- AL package compilation succeeded with zero errors and 41 warnings. No diagnostic references the modified table extension.
- Runtime acceptance has not been executed; the extension has not been published.
- After deployment, verify clearing with no Purchase/SANDACH descendants, blocking on a direct Purchase/SANDACH component, blocking on a Purchase/SANDACH component nested below an unmarked Assembly item, and allowing clearing despite stale Assembly/SANDACH descendants.
- Confirm that Purchase item validation and the restriction on manually enabling SANDACH on Assembly items remain unchanged.
