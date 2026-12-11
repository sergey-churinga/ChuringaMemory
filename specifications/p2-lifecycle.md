# ChuringaMemory P2 record lifecycle

P2 separates a proposed working change from accepted memory. An authorized user or client prepares a working record for an explicitly selected project. Reconciliation materializes the candidate and its baseline. The reviewer inspects the exact candidate and differences against the accepted state.

Acceptance is explicit and binds the intended candidate and reviewed baseline. A conflicting baseline requires renewed review. Acceptance records the decision and preserves access to the previous version through the supported history interface. An explicit rejection leaves the previously accepted record intact and retains the decision history.

For a decision interface that supplies an operation ID, preserve the original ID. If the response is lost, retrieve the recorded outcome for that ID before considering another request. A receipt, a completed local operation and a subsequent read of accepted content answer different questions. Verify accepted content through the read interface in the same project.

The default MCP tools and Workspace HTTP v1 are read-only. The public lifecycle described here does not specify a write endpoint, capability format or storage path.
