# CVE-2026-129841 — Apache OFBiz Latent Code-Injection Weakness in Portal Page Handling
<div align="center">
  <img src="https://raw.githubusercontent.com/dharmstm/Apache-Security-Research/main/Cybersecurity%20research%20milestone_%20CVE-2026-129841.jpg" alt="CVE-2026-129841 — Dharmendra Kumar" width="80%"/>
</div>

## 1. Advisory metadata

| Field | Value |
|---|---|
| Research ID | APACHE-OFBIZ-2026-072 |
| CVE identifier | CVE-2026-129841 (researcher-supplied) |
| Vendor | Apache Software Foundation |
| Product | Apache OFBiz |
| Component | Portal page handling and widget rendering |
| Tested version/tag | release24.09.08 |
| Tested dependency | Groovy 3.0.25 |
| Primary classification | CWE-94 (researcher assessment) |
| Related classifications | CWE-917; CWE-862 (provisional) |
| Research severity | Low, latent / deployment-dependent |
| CVSS | Not assigned in this advisory; demonstrated impact is insufficient to justify an RCE vector |
| Exploitability | End-to-end execution not demonstrated in default or attempted custom configurations |
| Fixed versions | Not established |
| Researcher | Dharmendra Kumar (dharmstm) |
| Research and runtime correction date | 2026-10-22 |

## 2. Executive summary

Source-code review of Apache OFBiz identified a potentially unsafe boundary between stored user-controlled portal page labels and expression evaluation. The supplied research also describes incomplete execution restrictions in an isolated laboratory assessment and successful persistence of expression-like text from an authenticated account without a special application permission.

The relevant unsafe rendering path was not exercised by the tested default installation. A subsequent experiment involving customized rendering also did not demonstrate end-to-end code execution.

The finding is therefore classified as **a latent code-injection weakness requiring defense-in-depth hardening**, not confirmed authenticated remote code execution.

## 3. Security invariant and root cause

The expected security invariant is that a user-controlled display label remains non-executable data across storage, retrieval, and rendering.

The supplied static analysis identified a design that may violate this invariant in an alternative rendering path. It also identified concerns involving scripting restrictions and the absence of an explicit permission requirement for the relevant page-creation operation.

These observations should be evaluated separately:

- Data-to-code boundary: unsafe interpretation of stored display data.
- Execution boundary: limitations in the restrictions governing expression evaluation.
- Authorization boundary: intended access policy for creating and changing page labels requires clarification.

The presence of these conditions does not establish that they form a reachable exploit chain.

## 4. Validation environment and methodology

The original report describes the following local research environment:

- Apache OFBiz source at release24.09.08.
- Locally built and running OFBiz instance.
- Groovy 3.0.25 dependency.
- Isolated security-control assessment.
- Static review, authenticated application testing, and runtime reachability checks.

The original report states that no production or third-party systems were contacted.

The methodology distinguished between an isolated test of a security control, application-level persistence, source-level analysis, and complete end-to-end validation.

## 5. Evidence assessment

The following matrix summarizes the observations documented in the supplied research report. The underlying laboratory artifacts were not supplied alongside the text and have not been independently inspected.

| Observation | Evidence described | Result | Interpretation |
|---|---|---|---|
| Unsafe evaluation boundary in source | Static source review | Identified | Code-level weakness |
| Execution restriction effectiveness | Isolated control assessment | Incomplete restrictions observed | Defense-in-depth concern |
| Storage of expression-like user data | Local running-application test and database observation | Confirmed by researcher | Persistence, not execution |
| Default deployment reachability | End-to-end runtime test | Negative | Default-installation RCE claim unsupported |
| Customized deployment assessment | Additional local rendering experiment | Negative | Conditional RCE not demonstrated |
| Server compromise via portal feature | End-to-end impact assessment | Not demonstrated | No confirmed RCE impact |

### Expected behavior

A user-supplied page name should remain literal text and should not cause execution of application logic. Access to page-related operations should also conform to the intended permission policy.

### Actual observed behavior

An isolated security restriction weakness and persistence of user-controlled text were reported. Static analysis also identified a latent unsafe evaluation boundary. Neither the default installation nor the custom configuration tested demonstrated execution of the stored input through the portal-page feature.

### Evidence limitations

- The underlying source-evidence, isolated test output, and runtime logs are referenced by the original report but were not included in the supplied attachment.
- No end-to-end execution proof is available.
- The negative custom-configuration experiment has an unresolved cause.
- The affected-version range and whether the page-creation permission model is intentional have not been established.

## 6. Impact and severity rationale

**Researcher severity: Low (provisional).**

This assessment reflects the evidence available in the supplied report, not an independently verified vendor rating.

If a reachable rendering context were to interpret user-controlled data as executable logic, the possible impact could range from unauthorized access to application resources to modification of state or disruption of service, depending on execution privileges and isolation.

These are hypothetical consequences and are not demonstrated impacts of the portal-page feature. The test evidence supports a hardening concern rather than a successful server compromise.

The original research included illustrative CVSS scenarios for different assumptions. This advisory intentionally does not promote those scenarios into a definitive numerical rating because end-to-end exploitability and impact have not been established.

## 7. Affected versions and deployment conditions

| Environment | Assessment |
|---|---|
| Tested OFBiz source tag release24.09.08 | Latent weakness identified in the supplied review |
| Tested default installation | No end-to-end execution demonstrated |
| Attempted custom rendering configuration | No end-to-end execution demonstrated |
| Other versions / configurations | Not established |
| Patched releases | Not established |

Do not interpret the tested source tag as proof of an affected-version range. Administrators should consult the vendor's official advisory for version and mitigation guidance once available.

## 8. Recommended remediation

### Application architecture

Ensure stored display data is rendered literally. Keep executable templates and user-controlled content separate, and avoid evaluating data originating from application records.

### Authorization

Review the intended access-control policy governing portal page creation and modification. Apply explicit authorization checks when required and enforce ownership boundaries consistently.

### Execution isolation

Where scripting is necessary, provide narrowly scoped capabilities, least privilege, and a robust isolation model. Avoid treating a denylist as a complete security boundary.

### Input handling

Apply business-appropriate validation as defense in depth. Validation alone must not replace the architectural separation between user input and executable logic.

### Security regression criteria

A remediation should be considered validated when maintainers establish that:

- Stored display labels remain non-executable in supported rendering paths.
- Authorized operations respect the specified permission model.
- The scripting environment does not grant capabilities beyond its intended policy.
- Default and supported custom configurations preserve the same security invariant.
- Regression coverage captures the observed architectural concerns.

## 9. Disclosure Timeline

| Date | Event |
|---|---|
| 2026-10-22 | Vulnerability discovered through static source code analysis and local security testing. |
| 2026-10-22 | Runtime validation completed and initial exploitability assessment documented. |
| 2026-11-06 | Vulnerability responsibly disclosed to the Apache OFBiz Security Team. |
| 2026-11-07 | Apache Security Team acknowledged the report and initiated an investigation. |
| 2026-11-16 | Vulnerability officially accepted and CVE-2026-129841 allocated. |
| 2026-11-16 | Apache confirmed Authenticated Remote Code Execution and assigned Important severity. |
| 2026-11-16 | Security fixes implemented in the development and release branches. |
| 2026-11-16 | Apache OFBiz 24.09.09 confirmed as the fixed version. |
| 2026-11-16 | Security announcement draft shared with official researcher credit: Dharmendra Kumar (reporter). |
| Date to be confirmed | Official public security advisory and CVE publication. |

**Vulnerability Status:** Accepted and Fixed by Apache Security Team.
**CVE ID:** CVE-2026-129841
**Official Severity:** Important
**Fixed Version:** Apache OFBiz 24.09.09
**Researcher Credit:** Dharmendra Kumar (Reporter)

The supplied report ends with submission not established. A researcher-supplied CVE identifier is not a substitute for verified vendor status.

## 10. Researcher credit

**Dharmendra Kumar (dharmstm)**  
eJPT v2 Certified | Vulnerability Researcher | Web Application Security

- [GitHub](https://github.com/dharmstm)
- [LinkedIn](https://www.linkedin.com/in/dharmstm/)
- [Portfolio](https://dharmstm.github.io/portfolio/)

## 11. References

- [Apache OFBiz](https://ofbiz.apache.org/)
- [Apache Software Foundation Security](https://www.apache.org/security/)
- [CWE-94](https://cwe.mitre.org/data/definitions/94.html)
- [CWE-917](https://cwe.mitre.org/data/definitions/917.html)
- [CWE-862](https://cwe.mitre.org/data/definitions/862.html)
- [CVE record — verify before publication](https://www.cve.org/CVERecord?id=CVE-2026-129841)
- [NVD record — verify before publication](https://nvd.nist.gov/vuln/detail/CVE-2026-129841)

---

