# Contributing to Woolbit

Woolbit is in the design stage. Contributions are welcome under the [MIT license](LICENSE). Start with a small change that someone else can verify.

## Start with a support case

Describe a real task with fictional data. Identify the requester, account, operator, target, intended outcome, what a customer sees, and the evidence that would prove the result. Include one success and one refusal or failure. Follow the [laptop example](examples/README.md).

For a new operation, document its versioned inputs, required permissions, machine impact, supported platforms, limits, cancellation, retry behavior, expected evidence, and recovery. Explain what can go wrong if an event is delayed, duplicated, or arrives after a permission change.

## Engineering direction

- Keep the decision logic in portable C17. Isolate OS, storage, transport, and model access behind small interfaces. Pass time, identity, observations, and policy explicitly.
- Specify ownership, lifetimes, lengths, and error paths at every C boundary. Bound allocations and parsing. Test malformed input, run warnings and sanitizers, and fuzz parsers before exposing them to untrusted traffic.
- Prefer platform facilities and existing, maintained implementations of security-sensitive protocols. For each new dependency record its purpose, version, license, size, transitive requirements, maintenance plan, and why a simpler option is insufficient.
- Keep presentation separate from authorization. Test the API directly under multiple accounts and roles. A hidden button is a usability choice.
- Keep examples synthetic. Exclude credentials, customer exports, session captures, private keys, payment data, and real logs from commits and public issues.

## Proposed change checklist

- [ ] Explain the user outcome and the agent operation.
- [ ] Update affected contracts, examples, and acceptance cases together.
- [ ] State what was observed, simulated, or left untested.
- [ ] Include a failure case, access check, and recovery path for each effect.
- [ ] For visual changes, verify keyboard use, reduced motion, narrow layouts, and the actual customer view.
