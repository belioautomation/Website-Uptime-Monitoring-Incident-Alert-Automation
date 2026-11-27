# Testing Plan

Run these scenarios before activating the workflow.

| Scenario | Expected result |
|---|---|
| First check returns UP, no history | No alert; append monitoring row |
| Next check remains UP | No alert; append monitoring row |
| Website changes from UP to DOWN | One failure alert; append monitoring and failure event |
| Website remains DOWN | No duplicate failure alert; append monitoring row |
| Website changes from DOWN to UP | One recovery alert; append monitoring and recovery event |
| Website remains UP | No duplicate recovery alert; append monitoring row |
| Website is inactive | Skip HTTP check |

Also test a timeout or DNS/network failure. Verify that the HTTP Request node passes a usable result to the analysis Code node; HTTP status handling alone may not cover all connection errors.
