# 94 Remastered admin toolkit

Current script release: **v1.0.37**

The script's `SCRIPT_VERSION` constant is the source of truth for the menu subtitle and configuration filename. Bump it for each release and create a matching Git tag.

## Cache-safe loader

Do not load the script through a cached worker URL or a bare `/main/` URL. Use a changing query string when fetching the GitHub file:

```lua
local url = "https://raw.githubusercontent.com/hamzatuss/stuff/main/94-remasterd-script-best-open-source-btw_1789253698414_oHeswyze14.txt?cb=" .. DateTime.now().UnixTimestampMillis
loadstring(game:HttpGet(url))()
```

For a pinned release, use the tag URL (for example `/v1.0.18/`) instead of `/main/`; tags are immutable and avoid branch-CDN delay.

Release v1.0.1 removed the unreliable client-only godmode path that caused post-death lag; reliable godmode requires a server-side damage exemption.
Release v1.0.2 adds the Utilities tab with instant reanimate prompt handling.
Release v1.0.3 adds a separate instant flag-capture prompt toggle in Utilities.
Release v1.0.4 adds a rebindable key for toggling click-explosion mode.
Release v1.0.5 resolves ACS launchers dynamically instead of requiring `RPG-7V3`.
Release v1.0.6 adds force-third-person and unlock-zoom camera controls.
Release v1.0.7 hides the ACS first-person viewmodel while force-third-person is enabled.
Release v1.0.8 adds a local Anti-Aim tab with configurable yaw/pitch, spin, jitter, and random modifiers.
Release v1.0.9 applies pitch to the head joint only and adds an optional camera-relative reference mode.
Release v1.0.10 applies pitch after ACS camera updates to the visible head/arms rig and viewmodel.
Release v1.0.11 adds FOV-based auto-shooting with an independent visibility-check toggle.
Release v1.0.12 removes the unused Anti-Aim feature and improves Auto-fire state, cooldowns, and status reporting.
Release v1.0.13 adds a reversible ACS visual No Recoil toggle for camera/weapon recoil and recoil sway.
Release v1.0.14 adds a separate reversible visual No Weapon Sway toggle for ACS movement/viewmodel sway.
Release v1.0.15 adds a camera-spring fallback for ACS loadouts that do not expose the legacy movement-sway flag.
Release v1.0.16 hooks ACS `swayRecoil.accelerate`, which is the mouse-look weapon-sway path on the observed client.
Release v1.0.17 pins the ACS viewmodel to its camera-relative offset as a final mouse-look sway fallback.
Release v1.0.18 moves that viewmodel fallback to `RenderPriority.Last` to avoid render-phase jitter.
Release v1.0.19 removes the conflicting viewmodel pin; the remaining sway hook will be replaced after live ACS callback inspection.
Release v1.0.20 clears ACS's `viewmodel_artifical` and weapon-position springs, which were identified as the remaining mouse-look sway state.
Release v1.0.21 hooks ACS's `Wiggle.Wiggle` grip transform, the direct mouse-look weapon-sway path.
Release v1.0.22 suppresses ACS's direct `UserInputService:GetMouseDelta()` viewmodel input while No Weapon Sway is enabled, and restores the input hook on disable/unload or loadout changes.
Release v1.0.23 uses a direct `UserInputService.GetMouseDelta` hook for executors that restrict metamethod APIs.
Release v1.0.24 hooks the ACS mouse-look frame callback and reapplies the camera-relative viewmodel root after ACS updates, avoiding a competing render-phase pin.
Release v1.0.25 locks the observed `view_model.AnimBase.Clone` sway joint after ACS updates instead of moving the whole viewmodel, preserving the weapon handle/muzzle chain.
Release v1.0.26 also locks the residual `view_model.AnimBase` camera-relative root transform at a post-ACS render priority.
Release v1.0.27 detects ACS `Aiming`, releases the lock during the aim/un-aim tween, then captures and locks the resulting ADS or hip-fire pose.
Release v1.0.28 adds the Ballistics tab with a local shot-trajectory preview using the equipped gun’s muzzle, ACS bullet speed, drop/acceleration, collision stopping, and configurable duration/segments.
Release v1.0.29 adds a filled predicted-impact box around the first player, vehicle, or world object intersected by the preview path.
Release v1.0.30 filters that box to player characters and recognized vehicle models only, ignoring barriers, terrain, and scenery.
Release v1.0.31 keeps the trajectory preview attached to launcher tools while ACS is transitioning their `Equipped/Shoot` state during equip animations.
Release v1.0.32 fixes the non-stopping preview so collision detection can still identify a target without truncating the displayed trajectory.
Release v1.0.33 corrects first-person launcher viewmodels whose world-space handle is behind the camera, keeping the RPG-22 trajectory visible from the camera-facing muzzle plane.
Release v1.0.34 ignores scenery when stopping/highlighting the preview, so lobby props and barriers no longer hide the RPG-22 trajectory before a player or vehicle target.
Release v1.0.35 makes the trajectory itself non-colliding; raycasts are used only to find a player/vehicle for the impact box and never truncate the line.
Release v1.0.36 fixes the RPG-22 post-arming viewmodel direction by using the camera aim axis when the handle is behind the camera, increases trajectory visibility, and restores an explicit stop-at-first-collision toggle.
Release v1.0.37 keeps launcher animations native by skipping the no-sway viewmodel lock for RPG/launcher tools, preventing the weapon model from disappearing after camera movement.
