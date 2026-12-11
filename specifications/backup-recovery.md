# ChuringaMemory Backup and Recovery

The basic workflow creates an encrypted snapshot, verifies it, and restores it into a new staging location. A protected user credential is required to decrypt the snapshot. Keep access to the recovery credential independent of the archived data.

The snapshot may contain accepted project records and relevant working and P2 state. Verify the actual scope and integrity before treating it as a recovery copy. Do not assume that a project snapshot contains Git history. Existing verified generations are retained. Avoid concurrent writes by external editors during capture.

Verify the encrypted archive and its manifest, then restore to a fresh staging directory. Confirm project identity and the P2 transaction state before opening the recovered store. Use a fresh context request to confirm that the expected checkpoint can be read from the restored project. Keep the active store intact until recovery has been checked. A staged restore does not itself switch the active store.

This document describes the product memory recovery workflow. A separate operator workflow can handle Git containers and has its own tools and requirements.
