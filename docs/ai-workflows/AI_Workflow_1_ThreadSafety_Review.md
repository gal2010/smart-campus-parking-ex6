# AI Workflow #1 - JavaFX Thread-Safety Review (TODO 3)

## Prompt
> Hi, we're working on a JavaFX 25 client for a parking system. The push callback below gets called from the OCSF background socket reader thread, not from the UI thread. Can you review it and explain why updating the ObservableList and the Label directly from that thread breaks JavaFX thread confinement? Then please rewrite wirePushListener so it uses Platform.runLater safely.

```java
private void wirePushListener() {
    // --- VULNERABLE CROSS-THREAD UI UPDATE (Fix in TODO 3!) ---
    service.onSpotUpdated(updatedSpot -> applySpotUpdate(updatedSpot));
}

void applySpotUpdate(ParkingSpotDTO updated) {
    ...
    spotItems.set(i, updated);      // ObservableList bound to TableView
    ...
    updateSummaryCounters();        // Label.setText(...)
    updateActionButtonsState();     // Button.setDisable(...)
}
```

## AI Diagnosis

**1. Which thread runs the callback?**
`EnhancedClient.onPush(...)` dispatches `SPOT_UPDATED` envelopes on the OCSF socket reader thread
(`OCSF-ClientReader-localhost:<port>`), not on the JavaFX Application Thread. So `applySpotUpdate(...)`
currently executes on a background thread.

**2. Why is this a violation?**
- JavaFX's Scene Graph is **single-threaded (thread confinement)**: every live node (`TableView`, `Label`,
  `Button`) and every `ObservableList` bound to one may only be mutated on the FX Application Thread.
- `spotItems` is the backing list of `spotsTable`. Calling `spotItems.set(...)` fires `ListChangeListener`s
  synchronously, so the `TableView` skin re-lays out its cells **on the OCSF thread** while the FX thread
  may be rendering the same cells at the same time - a data race with no synchronization.
- Typical symptoms: `IllegalStateException: Not on FX application thread`, `IndexOutOfBoundsException`
  inside `VirtualFlow`, ghost/duplicated rows, counters that do not match the table, or rare UI freezes.
  The bug is intermittent, which makes it dangerous: it may pass manual testing and fail in a demo.
- `Label.setText(...)` and `Button.setDisable(...)` (called by `updateSummaryCounters` /
  `updateActionButtonsState`) have the same problem.

**3. Fix - hand the work back to the FX thread with `Platform.runLater`:**
```java
private void wirePushListener() {
    service.onSpotUpdated(updatedSpot -> Platform.runLater(() -> {
        applySpotUpdate(updatedSpot);
        showInfo("[LIVE PUSH] Spot " + updatedSpot.spotId() + " -> " + updatedSpot.status()
                + " (v" + updatedSpot.version() + ")");
    }));
}
```
- `Platform.runLater` enqueues the lambda on the FX event queue and returns immediately, so the OCSF
  reader thread is never blocked and can keep reading the socket.
- Pushes are applied in arrival order (the FX queue is FIFO), so versions never go backwards.
- `ParkingSpotDTO` is an immutable `record`, so passing it across threads is safe without copying.
- Do **not** use `Platform.runLater(...)` + `.get()`/latches inside the callback - that would block the
  reader thread and could deadlock.

**4. Verification:** `test03_liveServerPushUpdatesTableSafelyOnFxThread` records
`Platform.isFxApplicationThread()` inside a `ListChangeListener`. Before the fix it reports
`OCSF-ClientReader-localhost:5569`; after the fix it must report the FX thread and pass.
