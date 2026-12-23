MT7620 upstream series, 23 December 2026

Each branch preserves its local commit IDs and includes its prerequisites in Git history. Patch counts below describe the series above the stated base. Draft branches are available for review and may still need revisions. Publication here does not submit them to a mailing list.

Ethernet net v4 preparation and the close/XDP concurrency reproduction remain in progress. No completed v4 exists to publish. WED lifetime investigation remains separate.

| Branch | Patches | Series base | Head | Status |
| --- | --- | --- | --- | --- |
| [mt7620/ethernet-net-v3-sent](https://github.com/dormancygrace/net-next/tree/mt7620/ethernet-net-v3-sent) | 8 | 1652daa01848 | 9c31b15c0385 | Sent to netdev. Commit 8 has an inaccurate reset rationale. Normal close/XDP concurrency testing and v4 are pending. |
| [mt7620/netfilter-rfc-v5-sent](https://github.com/dormancygrace/net-next/tree/mt7620/netfilter-rfc-v5-sent) | 2 | 73726e7bf8e6 | 77645e07741f | Sent to netfilter-devel. |
| [mt7620/phy-v8-draft](https://github.com/dormancygrace/net-next/tree/mt7620/phy-v8-draft) | 1 | 52ea7895c537 | 2b04791aea14 | Signed draft, not mailed. Reposting waits for net-next reopening. |
| [mt7620/ethernet-fe-rfc-v6-draft](https://github.com/dormancygrace/net-next/tree/mt7620/ethernet-fe-rfc-v6-draft) | 3 | 8de167a1bf21 | 280be93fbc79 | Draft. Includes Ethernet resource fixes and two Ho Jie Feng prerequisites below its series base. Needs final review and DCO before mailing. |
| [mt7620/dsa-rfc-v6-draft](https://github.com/dormancygrace/net-next/tree/mt7620/dsa-rfc-v6-draft) | 8 | 5787a6661e6b | 90f6a242f0d8 | Draft. Includes FE, port-isolation fix and PHY prerequisite below its series base. Tag protocol ID 39. Needs final review and DCO before mailing. |
| [mt7620/ppe-net-v2-draft](https://github.com/dormancygrace/net-next/tree/mt7620/ppe-net-v2-draft) | 2 | 9c31b15c0385 | 16d7acfa7019 | Signed draft. Depends on Ethernet net v3. Drops unreachable initialization check from sent PPE v1. Not mailed. |
| [mt7620/ppe-mt7620-rfc-draft](https://github.com/dormancygrace/net-next/tree/mt7620/ppe-mt7620-rfc-draft) | 12 | 8fb1ec59ae0f | d726a05a9fbb | Experimental unsigned draft. Includes DSA/FE/PHY and historical three-patch PPE prerequisites. That prerequisite stack still contains the redundant initialization check dropped from PPE net v2. Further refresh is pending. Routed standalone TCP without VLAN, MTU <=1500. Ingress port discrimination and FOE boundary fallback remain limitations. |
| [mt7620/socinfo-rfc-v1-sent](https://github.com/dormancygrace/net-next/tree/mt7620/socinfo-rfc-v1-sent) | 1 | 39639ed45112 | b6290f733570 | Previously sent RFC. Board integration needs platform DT changes as well. |
| [mt7620/restart-v1-sent](https://github.com/dormancygrace/net-next/tree/mt7620/restart-v1-sent) | 1 | 32f501970f1d | db6a1ed5db75 | Previously sent MT7620 warm-restart patch. |
| [mt7620/pdma-v2-accepted](https://github.com/dormancygrace/net-next/tree/mt7620/pdma-v2-accepted) | 3 | a219d9ce3b85 | b03c40779893 | Historical submitted series, already accepted in upstream net-next. Published for reference. |
| [mt7620/tx-offload-rfc-draft](https://github.com/dormancygrace/net-next/tree/mt7620/tx-offload-rfc-draft) | 1 | 275b0fb27eae | a38d9049583d | Experimental unsigned TX offload draft on older Ethernet FE v6. Needs rebasing onto current FE/DSA and renewed testing. Not mailed. |

The FE, DSA and experimental PPE branches preserve their tested December 22 dependency stacks. They have not been silently rebased onto the December 23 revisions. PPE resource fixes v2 includes the exact sent Ethernet net v3 prerequisite. The PHY commit embedded in the DSA history has the same code as the separately signed PHY v8 branch.

Checked official target heads at publication

- net/main c7e9456f54e0ca943a63b627386add955565b9fb
- net-next/main 52ea7895c537e60cb3b6e15831ab729d3f9fac2e
- nf-next/main 73726e7bf8e67ff0c71e4034a23d16afb6412304
