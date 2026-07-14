# Quality Audit Report

## 1. O(N²) List Sorting in Kill Replacement Loop
1. **File(s) and lines:** `shadowmen/entities.py`, lines 662-673 (`_spawn_replacement` inside `_handle_predator`).
2. **Specific problem:** The `_spawn_replacement` method is called inside a `for _ in range(kill_count)` loop in `_handle_predator`. It sorts the entire `self.people` array by distance to the predator on every single call to select parents.
3. **Why it matters:** If the predator kills multiple agents in a single tick, sorting the array repeatedly degrades performance to O(K * N log N), causing an unnecessary CPU spike.
4. **Proposed fix:** Hoist the sorting operation out of `_spawn_replacement`. Calculate the `parents` pool once inside `_handle_predator` before the `for _ in range(kill_count)` loop, and pass the pre-computed `parents` list into `_spawn_replacement`.
5. **Overlap:** This modifies `shadowmen/entities.py`, but touches different lines than other items in this file. There is no region overlap.

## 2. Incomplete State Reset During Evolution
1. **File(s) and lines:** `shadowmen/entities.py`, lines 675-688 (`_evolve`).
2. **Specific problem:** When a new generation is created, the less fit individuals are overwritten with a new genome, and their `energy` and `state` are reset, but their `age` and `max_age` are preserved.
3. **Why it matters:** Inheriting the previous iteration's age means the newly evolved individual might be very close to `max_age` and will die of old age almost immediately in the new generation, skewing fitness metrics.
4. **Proposed fix:** Add `loser.age = 0` inside the `for loser in ranked[len(parents):]:` block in `_evolve()` to properly reset the lifecycle of reincarnated individuals. Optionally re-roll `loser.max_age`.
5. **Overlap:** This modifies `shadowmen/entities.py`, but touches different lines than other items in this file. There is no region overlap.

## 3. Desynced Single-Instance Lock Release
1. **File(s) and lines:** `shadowmen/config.py`, lines 130-149 (`release_single_instance_lock`).
2. **Specific problem:** The lock handle is closed, which releases the OS lock, and then `LOCK_FILE.unlink()` removes the file. A race condition exists where a new instance could acquire the lock on the existing file just before this exiting instance unlinks it.
3. **Why it matters:** The new instance will believe it holds the lock because it opened the file before deletion, but subsequent instances will also succeed in taking the lock by creating a new lock file. The single-instance guarantee silently breaks.
4. **Proposed fix:** Do not unlink the `LOCK_FILE` in `release_single_instance_lock()`. Simply release the lock and close the handle. `fcntl.flock` and `msvcrt.locking` handle leftover files safely.
5. **Overlap:** This modifies `shadowmen/config.py`, but touches different lines than other items in this file. There is no region overlap.

## 4. Mid-Air Hovering Bug on Exhaustion
1. **File(s) and lines:** `shadowmen/entities.py`, lines 105-108 (inside `Person.update`).
2. **Specific problem:** If an agent's energy reaches `0` while they are in the `"fall"` or `"jump"` state, they are forced into the `"crouch"` state via `_pause("crouch", ...)`. The `_pause` method sets `vy = 0.0` and bypasses gravity physics in `_fall_step`.
3. **Why it matters:** It visually breaks the physics simulation, resulting in shadow people floating inexplicably in the middle of the screen until their energy regenerates or the timer expires.
4. **Proposed fix:** Guard the exhaustion pause so it only triggers if the agent is grounded. For example: `if self.energy <= 0 and self.state not in ("fall", "jump", "climb"): self._pause("crouch", ...)`
5. **Overlap:** This modifies `shadowmen/entities.py`, but touches different lines than other items in this file. There is no region overlap.

## 5. Unhandled Rejection in Legacy Migration
1. **File(s) and lines:** `shadowmen/config.py`, lines 62-63 (`migrate_legacy_files`).
2. **Specific problem:** The migration function attempts to create config and data directories using `CONFIG_DIR.mkdir(parents=True, exist_ok=True)` without catching `OSError` or `PermissionError`.
3. **Why it matters:** If the user runs the app in an environment with restricted permissions (e.g., a read-only home or isolated container), this unhandled error will crash the application immediately during startup.
4. **Proposed fix:** Wrap the `mkdir` calls in a `try...except OSError:` block, log the failure, and allow the application to proceed using in-memory defaults if persistence is unavailable.
5. **Overlap:** This modifies `shadowmen/config.py`, but touches different lines than other items in this file. There is no region overlap.

## 6. Silent Failure in Autostart Removal
1. **File(s) and lines:** `shadowmen/ui/panel.py`, lines 568-573 (`_on_uninstall_autostart`).
2. **Specific problem:** If `AUTOSTART_FILE` is `None` (which occurs on macOS or unsupported platforms), `AUTOSTART_FILE.exists()` will raise an `AttributeError`.
3. **Why it matters:** Users on unsupported platforms attempting to click "Uninstall Autostart" in the UI will experience an unhandled exception, potentially crashing the preferences panel, instead of the action degrading gracefully.
4. **Proposed fix:** Change the condition to `if AUTOSTART_FILE is not None and AUTOSTART_FILE.exists():`.
5. **Overlap:** This modifies `shadowmen/ui/panel.py`, and does not overlap with any other items.
