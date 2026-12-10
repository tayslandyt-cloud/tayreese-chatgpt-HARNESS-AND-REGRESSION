# Fix Verification

Use this file to prove that a correction prevents the original failure, rather than merely changing the wording.

## Verification record template

### [YYYY-MM-DD] Fix name
- **Original failure:**
- **Correction made:**
- **Test input / scenario:**
- **Expected behavior:**
- **Observed behavior:**
- **Evidence:**
- **Result:** Pass / Fail / Needs follow-up
- **Related mistake-log entry:**

## Verification rules

1. Recreate the original conditions as closely as practical.
2. Test the exact failure mode, not an easier substitute.
3. Check for side effects introduced by the fix.
4. Record evidence and the date.
5. If the test fails, reopen the mistake and update the prevention rule.
6. A fix is not "verified" until a relevant test passes.
