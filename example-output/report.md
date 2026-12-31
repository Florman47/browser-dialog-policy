### Synthetic dialog decisions

Cases: 6; accepted: 4; review: 2.

- notice: accepted; policy and fixture outcome matched; handler removed: true
- confirm-yes: accepted; policy and fixture outcome matched; handler removed: true
- confirm-no: accepted; policy and fixture outcome matched; handler removed: true
- fixed-prompt: accepted; policy and fixture outcome matched; handler removed: true
- unexpected: review; dialog_policy_mismatch; handler removed: true
- absent: review; dialog_missing; handler removed: true

Original synthetic alert/confirm/prompt workflow only; no beforeunload, native print dialog or production transaction handling.

Raw dialog messages and prompt responses are not copied into reports or event logs.
