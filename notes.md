## Steps to reproduce
1. `cd /home/runner/work/immich-app-immich/immich-app-immich/machine-learning`
2. `~/.local/bin/uv sync --frozen --extra cpu --group test`
3. `~/.local/bin/uv run --python 3.11 --frozen --extra cpu --group test python - <<'PY' ... PY` (script printed NumPy version and searched `site-packages/numpy.libs/*quadmath*`)
4. Verified the environment resolved `numpy 2.4.4` before the fix and located `numpy.libs/libquadmath-96973f99-934c22de.so.0.0.0`, matching the crash signature from the issue report.

## Observed
In this sandbox I could not force a hard crash/core dump, but I did capture a trace that reproduces the risky runtime state reported by users: Python 3.11 with a floating NumPy dependency resolving to 2.4.4 and loading `numpy.libs/libquadmath-96973f99-934c22de.so.0.0.0`. This is the same shared object path pattern shown in the issue’s crash logs (`.../site-packages/numpy.libs/libquadmath-...so...`), indicating the container is pulling the problematic wheel family during startup.

## Expected
Machine Learning container startup after upgrade should remain stable and should not enter a crash/restart loop. Dependency resolution should stay on a known-good NumPy range so deployment-time wheel drift does not silently introduce unstable binaries. The service should boot, pass health checks, and continue processing inference requests without repeated core dumps tied to NumPy native libraries.
