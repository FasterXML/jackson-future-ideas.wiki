#  Jackson STrategic Enhancement Proposals (JSTEP)

With Jackson 3, we want to start experimenting with something like "Jackson Big Ideas", maybe similar to Kafka [KIPs](https://cwiki.apache.org/confluence/display/KAFKA/Kafka+Improvement+Proposals).
Not unlike IETF RFCs, but bit smaller documents.

Name tentatively chosen is "JSTEP" (Jackson STrategic Enhancement Proposal").

## Proposed JSTEPs

1. Major version upgrade details: [JSTEP-1](JSTEP-1) (issue [#34](../issues/34))
2. Jackson 3 default setting, behavior changes: [JSTEP-2](JSTEP-2) (issue [#35](../issues/35))
3. `JsonNode` changes for Jackson 3: [JSTEP-3](JSTEP-3) (issue [#36](../issues/36))
4. Unchecked `JacksonException` to replace checked `JsonProcessingException`: [JSTEP-4](JSTEP-4) (issue [#37](../issues/37))

## Sources for new JSTEPs

Although any improvement idea can become a JSTEP, one good source is [Major Design Issues](Major-Design-Issues), which lists areas where current design limits implementation improvements.

## Other

More generic of Jackson 3 changes are improvement ideas are listed on [Jackson3 Changes](Jackson3+Changes) page; this is an older page also including some of changes already made.
