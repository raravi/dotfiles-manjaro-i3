# TODO

## Structure

Use this structure for each issue.

Status values used here: `Not started`, `Fixed`, `Monitoring`, `Closed`.

Leave a field empty if it does not apply (e.g. `Action` for a fixed issue).

- [ ] ISSUE N: Title
  - **Status:** ...
  - **Action:** ...
  - **Original issue:** ...
  - **Likely diagnosis:** ...
  - **Changes done:** ...
  - **Verified:** ...
  - **Rollback:**
    - **Temporary fallback:** ...
    - **Permanent rollback:** ...

## Issues

- [x] ISSUE 1: Keep Alacritty font scale consistent across monitors.
  - **Status:** Fixed.
  - **Action:**
  - **Original issue:** Alacritty windows became larger when switching from single-monitor mode to multi-monitor mode.
  - **Likely diagnosis:** Alacritty/winit was applying different per-monitor DPI scale factors as windows moved between the laptop and external displays.
  - **Changes done:** Set `WINIT_X11_SCALE_FACTOR=1` in the i3 terminal binding and `startup.sh`.
  - **Verified:** New Alacritty windows retain a consistent font size across monitor modes after adjusting the configured font size.
  - **Rollback:**

- [ ] ISSUE 2: Verify permanent NVIDIA DRM KMS stability across multiple boots.
  - **Status:** Monitoring.
  - **Action:** Continue testing cold boots and reboots with the dock connected; report any failure. If it recurs, test the Plymouth-disabled boot (see Proposed fix below) before trying any other mitigation. Mark `[x]` only after several boots pass without the boot-screen issue recurring.
  - **Original issue:** After some logins, the external monitors remained on the Manjaro boot/loading screen while only `eDP-1` was available to Xorg/i3.
  - **Likely diagnosis:** NVIDIA DRM KMS was not initialized early or consistently enough for SDDM/Xorg to claim the dock-connected outputs. In the failed boot, Xorg reported `Failed to acquire modesetting permission`, exposed only the Intel provider, and left the external displays on the boot framebuffer.
  - **Changes done:**
    - Backed up `/etc/default/grub` with `sudo cp /etc/default/grub /etc/default/grub.before-nvidia-kms`.
    - Added `nvidia_drm.modeset=1` to `GRUB_CMDLINE_LINUX_DEFAULT` in `/etc/default/grub`.
    - Regenerated GRUB with `sudo grub-mkconfig -o /boot/grub/grub.cfg`.
    - No initramfs rebuild was needed because this only changed the kernel command line and the temporary boot already loaded the module successfully.
    - Enabled NVIDIA DRM KMS early enough for SDDM/Xorg to claim the dock-connected outputs.
    - Proposed fix (de-prioritized, NOT yet applied): add `nvidia_drm.fbdev=0` to `GRUB_CMDLINE_LINUX_DEFAULT`. The NVIDIA GPU drives no console here (i915 owns fb0 and the VT), so its `nvidia-drmdrmfb` fb1 console could contend for DRM master at X startup. Evidence review (2026-09-11) showed `fbcon` stayed deferred and bound to i915 `fb0`, so this hypothesis is unproven; only revisit it if Plymouth is ruled out.
    - 2026-09-11 diagnosis (Plymouth): `plymouth-quit.service` (`/usr/bin/plymouth quit`) started at 15:39:01 and timed out after 20s (15:39:21); its `ExecStart` was killed by `TERM` and the service failed. `plymouth-quit-wait.service` remained stuck in `activating`. `sddm.service` declares `After=plymouth-quit.service`, but systemd `After=` does not require the unit to succeed, so SDDM started anyway the instant the timeout expired — while Plymouth still held the console/DRM master on the NVIDIA GPU. Xorg (NVIDIA(G0)) then failed with `Failed to acquire modesetting permission`. This matches the left-behind boot/loading screen on the externals.
    - Proposed fix (primary, NOT yet applied): test one boot with Plymouth disabled — remove `splash` (and optionally add `plymouth.enable=0`) from `GRUB_CMDLINE_LINUX_DEFAULT`, or `sudo systemctl mask plymouth-quit.service plymouth-quit-wait.service`. If the externals come up, keep Plymouth disabled or fix its shutdown so `plymouth quit` completes (and releases DRM) before SDDM starts. The dock and direct-HDMI findings rule out dock state as the cause: both `card1-DP-1` and `card1-HDMI-A-1` are NVIDIA outputs, and HDMI is connected directly to the laptop (not via the dock).
  - **Verified:** `NVIDIA-G0`, `HDMI-1-0`, and `DP-1-0` appeared correctly after the initial reboot, with no Xorg modesetting failure.
    - Regression on 2026-09-11 15:39: Xorg log shows `NVIDIA(GPU-0): Failed to acquire modesetting permission` / `NVIDIA(G0): Failing initialization of X screen`. The kernel had `card1-DP-1` and `card1-HDMI-A-1` connected, but X lost all NVIDIA outputs for the session, leaving the externals on the boot screen.
    - Logging out and back in did not restore the external outputs, confirming that SDDM kept the failed Xorg server alive; a full Xorg restart is required to retest initialization.
  - **Rollback:**
    - **Temporary fallback:** Remove `nvidia_drm.modeset=1` from the GRUB entry by pressing `e`, then boot with `Ctrl+X` or `F10`.
    - **Permanent rollback:** Restore `/etc/default/grub.before-nvidia-kms` if available, run `sudo grub-mkconfig -o /boot/grub/grub.cfg`, and reboot.

- [ ] ISSUE 3: `Ctrl+S` XOFF terminal freeze.
  - **Status:** Monitoring.
  - **Action:** Keep the flow-control tweak in `~/.zshrc` and monitor new shells for regressions:
    - Applied with `stty -ixon -ixoff` (`Ctrl+S` and `Ctrl+Q` both freed).
    - Not possible in i3 config: `exec` runs commands without a controlling tty, so `stty` fails with `standard input: Not a tty`.
  - **Original issue:** Pressing `Ctrl+S` in a terminal triggered XOFF flow control, freezing terminal output until `Ctrl+Q` (XON) was pressed. It looked like keys "doing nothing".
  - **Likely diagnosis:** The terminal line discipline interprets `Ctrl+S` as XOFF (stop output) and `Ctrl+Q` as XON (resume); this is default tty flow-control behavior, not a shell or i3 problem.
  - **Changes done:** Added `stty -ixon -ixoff` to `~/.zshrc` (line 17).
  - **Verified:** `grep -n 'stty' ~/.zshrc` shows the line; confirm new terminal sessions no longer freeze on `Ctrl+S`.
  - **Rollback:**
    - **Temporary fallback:** Run `stty ixon ixoff` to re-enable flow control (restores the XOFF freeze).
    - **Permanent rollback:** Remove the `stty -ixon -ixoff` line from `~/.zshrc`.

- [x] ISSUE 4: Remove unnecessary EFI BootNext entries from the GRUB menu.
  - **Status:** Fixed.
  - **Action:**
  - **Original issue:** After an update, GRUB displayed numerous firmware boot options alongside the usual entries.
  - **Likely diagnosis:** The GRUB package's `/etc/grub.d/31_efi_bootnext` script generated entries for firmware boot targets, including network, removable media, Manjaro, and Windows.
  - **Changes done:** Backed up `/etc/default/grub` to `/etc/default/grub.bak`, added `GRUB_DISABLE_BOOTNEXT=true`, and regenerated `/boot/grub/grub.cfg` with `sudo grub-mkconfig -o /boot/grub/grub.cfg`. The memtest entries were left enabled.
  - **Verified:** The regenerated configuration contains no EFI BootNext entries; Manjaro, Advanced options, Windows, UEFI Firmware Settings, and both memtest entries remain. The boot menu itself has not been verified after reboot.
  - **Rollback:**
    - **Temporary fallback:** Use the firmware boot menu to select a boot device.
    - **Permanent rollback:** Remove `GRUB_DISABLE_BOOTNEXT=true` from `/etc/default/grub` and run `sudo grub-mkconfig -o /boot/grub/grub.cfg`.

- [ ] ISSUE 5: Echo Dot Max connects without playing laptop audio.
  - **Status:** Monitoring.
  - **Action:** Monitor playback after reconnects and reboots; test Windows separately. Windows playback and switching between operating systems have not been verified since the changes.
  - **Original issue:** Echo Dot Max-355 connected over Bluetooth but laptop audio played through the built-in speakers on both Manjaro and Windows, after the speaker had been paired with both systems.
  - **Likely diagnosis:** On Manjaro, the Echo was connected in the reverse audio direction (`audio-gateway` and `bluez_input`), with no Echo output sink available. Later attempts to establish laptop-to-Echo A2DP playback reported `Protocol not available` and `Connection refused`. The underlying cause and the effect of each individual change were not isolated.
  - **Changes done:**
    - Forgot the laptop in the Alexa app, removed the Echo from Manjaro Bluetooth devices, and paired it again. The Echo was marked trusted.
    - Set `bluez5.roles = [ a2dp_source ]` in `~/.config/wireplumber/wireplumber.conf.d/51-a2dp-sender-only.conf` and restarted WirePlumber. This applies to all Bluetooth devices: it disables incoming A2DP audio, Bluetooth headset microphone profiles, and LE Audio roles, not just the Echo's reverse audio.
    - Removed a stored `off` profile for the Echo from `~/.local/state/wireplumber/default-profile`; that `off` profile had been set during troubleshooting. WirePlumber later stored `a2dp-sink-sbc` for the Echo.
    - After saying `Alexa, connect Bluetooth`, the Echo appeared as `bluez_output.CC_AF_E3_F3_32_75.1`; selected it with `pactl set-default-sink bluez_output.CC_AF_E3_F3_32_75.1`.
  - **Verified:** Audio played through the Echo on Manjaro, including after a disconnect and reconnect. Windows has not been retested.
  - **Rollback:**
    - **Temporary fallback:** Select the built-in speakers with `pactl set-default-sink alsa_output.pci-0000_00_1f.3.analog-stereo`.
    - **Permanent rollback:** Remove the `bluez5.roles` setting from `~/.config/wireplumber/wireplumber.conf.d/51-a2dp-sender-only.conf` and run `systemctl --user restart wireplumber` to restore the default Bluetooth roles; this may interrupt audio connections.

