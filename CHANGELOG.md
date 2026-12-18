# Changelog

## v0.2.0 (2026-12-18)

This first release of the fork adds Dropcam Pro v3 boot support and stricter configuration checks for every model. HD keeps its original USB and Wi-Fi boot sequence.

### Before updating

- Hosts now need `socat` and an existing direct route to the USB gadget. The tools leave host network settings unchanged and restrict transfers to the selected interface and camera address.
- Keep the camera isolated. The raw boot hook allows unauthenticated access. A camera already managed by Droprcam should use its matching installer for startup updates.
- The installer refuses existing startup hooks, account overrides, ambiguous flash layouts and missing or nonzero bad-block counts. It verifies dump size and SHA-256, rechecks the original contents before erase and requires confirmation of each write and sync.
- Offline configuration inspection and separate private backup directories help identify incompatible layouts and protect the original dump.

### Verification and limits

Simulated boot, transfer, inspection and flash failure tests passed. No fresh rooting operation or physical HD test was performed. The required bad-block counter has not been confirmed on a physical camera's RAM kernel. The installer will stop if the counter is unavailable. Flash operations still carry a risk of permanent damage.
