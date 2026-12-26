# P3.1 Verification Plan

P3.1 has no Rope implementation, so runtime behavior, allocation-failure paths, and sanitizer coverage cannot yet be exercised. The application contract-test expectations are in `docs/ROPE_CONTRACT_TESTS.md`.

For this stage, compile a minimal translation unit including only `rope.h` with the repository flags: `-D_POSIX_C_SOURCE=200809L -Iinclude -std=c11 -Wall -Wextra -Wpedantic -Werror`. Review `git diff --check` and verify the documented signatures match the decision record.

After Rope implementation, add a Rope-only test target without `-lncursesw`, exercise the full contract checklist, inject allocation failures at every allocation point, and run ASan/UBSan with leak detection. Those checks are not claims of P3.1.
