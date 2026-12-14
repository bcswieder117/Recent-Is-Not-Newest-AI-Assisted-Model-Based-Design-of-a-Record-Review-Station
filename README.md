# Recent Is Not Newest: AI-Assisted Model-Based Design of a Record Review Station

**Abstract**: The purpose of this study is to determine how a
laboratory inspection station can support near-real-time review
when the information available to the reviewer may differ from
the most recent observation. We approach this problem through
model-based systems engineering (MBSE) and AI-assisted design.
We developed five use cases, eight functional requirements,
an eight-component SysML v2 architecture, and an executable
software baseline. A discrete-event model and a multi-process
computational bench allow us to examine three review rules using
scripted inspection records. On the archived synthetic traces,
checking for a newer capture reduced stale accepted filings from
121 to 12 while mean resumption time remained nearly the same
(7.05 versus 7.06 s). Re-capture primarily reduced resumption
time, although it increased stale acceptance under the capture-
only rule. These results show why record currency and the
availability of valid review need to be considered separately.
Through implementation and verification, we also identified
deficiencies in the model concerning acknowledgment, evidence
identity, and freshness. We used AI to assist with design and
documentation, with the resulting artifacts subject to review
and executable checks. Further work would investigate whether
refusal rather than warning improves human review of inspection
records.
