## Goals

The OPSEC WG will document operational issues and best current practices with regard to network security. In particular, the WG will clarify the rationale for supporting current operational practices, addressing gaps in currently understood best practices, and clarifying liabilities inherent in security practices where they exist.

## Scope

The scope of the OPSEC WG includes the protection and secure operation of the forwarding, control, and management planes, and practices that support this. Documentation of operational issues, including those arising from the deployment, migration, coexistence, and deprecation of security mechanisms and protocols is in scope. Likewise, revision of existing operational security practices documents and proposals for new approaches and processes to solve operational challenges related to network security are in scope. The WG will also provide guidelines for covering security operations considerations.

Operational network security topics that fall within the scope of other active WGs should be addressed in those WGs. In particular, operational considerations for protocols being developed in active WGs are out of scope for the OPSEC WG. Such work belongs typically to the WGs responsible for developing those protocols or to corresponding protocol-specific WGs in the OPS Area.
For example, specifying general best practices for use of (D)TLS belongs to the TLS or UTA WGs. BGPsec operational considerations are covered in IDR WG. SIDROPS WG is responsible for the maintenance and operational considerations of all Secure Inter-Domain Routing (SIDR) components, except BGPsec. Documenting the operational aspects of securing the Internet routing system other than SIDR belongs to GROW WG. Providing guidance on IoT operational security belongs to IOTOPS WG.

## Method

The WG provides a venue for operational security experts, implementers, operators, and protocol developers to discuss, identify, measure, and document operational mitigations to current and emerging threats to inform protocol design, implementation, deployment, migration, and deprecation.

The work may result in the publication of Informational or Best Current Practices (BCP) RFCs. Taxonomy or problem statement documents may provide a basis for such documents.

### Guidance, Mitigations, and Operational Practices (Informational or BCP)

For each threat or set of threats addressed, the WG will produce a document that captures common practices related to secure network operation. This will be based on operational experience and expertise in emerging technical threats. A document might convey:

 * a threat or threats to be addressed,
 * current practices for addressing the threat,
 * protocols, tools, and technologies extant at the time of writing that are used to address the threat, and/or
 * the possibility that a solution does not exist within existing tools or technologies.

### Taxonomy and Problem Statement Documents  (Informational)

These are documents that describe the scope of particular operational security challenges or problem spaces without necessarily coming to conclusions or proposing solutions. Such documents might be the precursor to an Informational document.

While the principal input of the WG is operational experience and needs, the output should be directed toward providing guidance to the operators community, other WGs that develop protocols, or the protocol development community.

## Non-Goals

The OPSEC WG will not write or modify protocols. New protocol work must be addressed through a WG chartered for that work or via one of the individual submission processes. However, the OPSEC WG may take on documents related to the practices of using existing, extended, or new protocols.

The OPSEC WG will not serve as a venue for raw threat intelligence sharing or for research that does not directly inform protocol design.

## Milestones

| Date     | Milestone                                                                  | Associated documents                        | Intended Track        |
|----------|----------------------------------------------------------------------------|---------------------------------------------|:---------------------:|
| March 2027 | WG Adoption of "Security Operations Fundamentals and Guidance" document(s) |               | Informational or BCP       |
| July 2027 | WG Adoption of "Best Practices for Coordinated Vulnerability Disclosure Processes" document(s)  |               | Informational or BCP       |
| July 2027 | WG Adoption of "A Taxonomy of Current Threats" document(s) |               | Informational       |
| March 2028 | Submission of "Security Operations Fundamentals and Guidance" document(s) to the IESG for publication |               | Informational or BCP       |
| July 2028 | Submission of "Best Practices for Coordinated Vulnerability Disclosure Processes" document(s) to the IESG for publication  |               | Informational or BCP       |
| Dec 2028 | Submission of "A Taxonomy of Current Threats" document(s) to the IESG for publication |               | Informational       |

