Diagnose a slow or stalled panel.

## Troubleshooting a slow panel

Run `orca plugin logs eldridgeh.keel` on macOS or `orca-ide plugin logs eldridgeh.keel` on Linux for recent worker messages. Keel reports the operation name, elapsed threshold and number of active panel requests when a request takes over 10 seconds (25 seconds for a watch). These warnings are limited to one per 30 seconds and omit request arguments and response bodies. A warning means an operation is still pending, which can be normal for Helm or other long operations.

Each open panel limits ordinary transfers to six at a time and allows two concurrent watch reads separately. Agent handoffs bypass both queues. Keel batches permission requests while checking each action individually. Deployment status updates with an unchanged selector reuse the current Pod watch and related lists.

Hiding a retained panel pauses resource watches, recurring Events and log reads, overview samples, permission refreshes and setup status polling. Returning resumes them. Active port forwards, shell sessions and submitted installation jobs can keep running. Closing a frame cancels pending watch reads when Orca signals cancellation.

---

[All guides](https://github.com/eldridgeh/keel/wiki) · Next: [Development](https://github.com/eldridgeh/keel/wiki/Development)
