# AI Workflow #2 - Server-Crash UI Resilience Test Generation (TODO 5)

## Prompt
> Write a @Test @Order(5) JUnit 5 method named test05_serverCrashUpdatesBadgeAndDisablesButtons for ParkingBoardControllerTest. Start a temporary EnhancedServer on port 5572 via createStubServer(5572), connect a ParkingClientService and load ParkingBoardController via loadControllerAndConnect, abruptly close tempServer, and waitUntil controller.getConnectionBadgeText() equals 'Disconnected' while both isReserveButtonDisabled() and isReleaseButtonDisabled() return true.

(Context provided to the AI: `ParkingBoardControllerTest.java` and `ParkingBoardController.wireDisconnectListener()`.)

## AI Notes
- `createStubServer(...)` only constructs the server, so the test must call `tempServer.listen()` itself.
- A dedicated port (5572) isolates the crash from the shared stub server on 5569 used by tests 01-04.
- To make the assertion meaningful, the test first loads ZONE_A and selects A-01 so that Reserve/Release
  are **enabled** before the crash; otherwise "disabled" would already be true and prove nothing.
- `wireDisconnectListener()` already routes the OCSF disconnect callback through `Platform.runLater`,
  so all UI reads are done via `runOnFxThread(...)`.

## Generated Test (pasted into the TODO 5 section of ParkingBoardControllerTest.java)
```java
    @Test
    @Order(5)
    void test05_serverCrashUpdatesBadgeAndDisablesButtons() throws Exception {
        final int tempPort = 5572;
        EnhancedServer tempServer = createStubServer(tempPort);
        tempServer.listen();
        Thread.sleep(120);

        ParkingClientService service = new ParkingClientService("localhost", tempPort);
        try {
            ParkingBoardController controller = loadControllerAndConnect(service, "S-1001");
            assertEquals("Connected", runOnFxThread(controller::getConnectionBadgeText),
                    "Badge must show Connected before the crash");

            // Load ZONE_A and select a row so Reserve/Release become ENABLED before the crash
            CountDownLatch loadedLatch = new CountDownLatch(1);
            runOnFxThread(() -> {
                controller.getSpotItems().addListener((ListChangeListener<ParkingSpotDTO>) c -> {
                    if (controller.getSpotItems().size() == 3) {
                        loadedLatch.countDown();
                    }
                });
                controller.loadZoneAsync("ZONE_A");
                return null;
            });
            assertTrue(loadedLatch.await(3, TimeUnit.SECONDS), "Initial ZONE_A load must complete");
            waitUntil(2000, () -> runOnFxThread(() -> {
                controller.selectSpotById("A-01");
                return !controller.isReserveButtonDisabled();
            }));
            assertFalse(runOnFxThread(controller::isReleaseButtonDisabled),
                    "Release must be enabled while connected with a selected row");

            // Simulate a sudden server crash / Wi-Fi drop
            tempServer.close();

            waitUntil(3000, () -> "Disconnected".equals(runOnFxThread(controller::getConnectionBadgeText)));
            assertTrue(runOnFxThread(controller::isReserveButtonDisabled),
                    "Reserve button must be disabled after the server crashes");
            assertTrue(runOnFxThread(controller::isReleaseButtonDisabled),
                    "Release button must be disabled after the server crashes");
            assertTrue(runOnFxThread(controller::getStatusText).startsWith("Disconnected"),
                    "Status bar must explain the disconnect to the user");
        } finally {
            service.disconnect();
            tempServer.close();
        }
    }
```

## Result
`ParkingBoardControllerTest`: 5/5 GREEN (verified 3 consecutive full `mvn test` runs: 13/13 tests passing).
