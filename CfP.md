# Call for Papers

The 34th ACM Conference on Computer and Communications Security (CCS) seeks submissions presenting novel contributions related to all real-world aspects of computer security and privacy. Theoretical papers must make a convincing case for the relevance of their results to practice. Authors are encouraged to write the abstract and introduction of their paper in a way that makes the results accessible and compelling to a general computer-security researcher. In particular, authors should bear in mind that anyone on the program committee may be asked to review any paper.

CCS has two review cycles in 2027. For each submission, one of the following decisions will be made:

+ __Accept__: Papers in this category will be accepted for publication in the proceedings and presentation at the conference, possibly after making minor changes with the oversight of a shepherd.
+ __Minor revision__: Papers in this category are considered to be promising but need some minor additional work (e.g., minor experiments, proofs to minor lemmas). Authors will be given the opportunity to revise such papers for inclusion in the same cycle, in which case they should clearly explain in a separate note how the revisions address the comments of the reviewers. The revised paper will then be re-evaluated, and either accepted or rejected.
+ __Reject__: Papers in this category are declined for inclusion in the conference. Papers rejected from the first review cycle may not be submitted again (even in revised form) to the second review cycle.
Authors of each accepted paper must ensure that at least one author registers for the conference, and that their paper is presented in-person at the conference.

## Submission Policies and Instructions

All submissions must be received by 11:59 PM AoE (UTC-12) on the day of the corresponding deadline.

### By the abstract submission deadline

* All papers must be registered in the respective HotCRP instance with the definitive title, abstract, list of authors (including their order and affiliations), and track.
* Authors must declare their conflicts of interest as described below.

The title, abstract, author list, affiliations, and track will be frozen in HotCRP after this deadline. The title and abstract in the submitted PDF must match those registered in HotCRP. The title and abstract may be adjusted in the camera-ready version upon acceptance; the author list and affiliations cannot be changed. Paper bidding and assignment may start immediately after the abstract submission deadline, and accurate and complete author information is necessary to identify conflicts of interest.

### By the full paper submission deadline

* Submissions must be a PDF file in double-column [ACM format](https://www.acm.org/publications/proceedings-template) using the unaltered "sigconf" 2-column format, no more than 12 pages long, excluding the bibliography, well-marked appendices, and supplementary material. Note that reviewers are not required to read the appendices or any supplementary material. Authors must not alter the formatting defaults or remove whitespace (e.g., using negative vspaces, savetrees, or titlesec). The Computing Classification System (CCS) information, keywords, ACM reference format, and rights management information (e.g., DOI and ISBN) must be retained. The teaser figure is optional.
* All submissions must be properly anonymized. When referring to their previous work, authors are required to cite their papers in the third person, without identifying themselves. In the unusual case in which a third-person reference is infeasible, authors can blind the reference itself. Anonymity also applies to supplementary material and artifacts.
* All papers must include an "Open Science" appendix. Papers that raise ethical concerns must also include an "Ethical Considerations" appendix. Both appendices must appear after the main content and bibliography. See the policies below.
* Authors providing online artifacts must include the anonymous URL in both the paper and HotCRP by the submission deadline. The artifacts themselves may be uploaded within the three-day grace period described below.
* All authors must provide their ORCIDs through the profile page on HotCRP and acknowledge the submission terms by the submission deadline.
* Authors may submit up to a maximum of 7 papers at each cycle.

Papers that do not comply with the submission requirements will be desk-rejected without review. This is a matter of fairness to authors who comply with these requirements. The same 12-page limit applies to accepted papers; a paper that exceeds this limit at submission may require substantial changes to its content if accepted.

## Paper Submission Information

Submitted papers must not substantially overlap with papers that have been published or accepted for publication, or that are simultaneously in submission to a journal, conference, or workshop with published proceedings.

All submitted papers will be evaluated based on their merits, particularly their importance to practical aspects of computer and communications security and privacy, novelty, quality of execution, and presentation. Note that CCS does not accept SoK or survey papers.

Submitted papers may be rejected for being out of scope, at the discretion of the Program Chairs. Authors who have questions about whether their paper is in scope are encouraged to ask the Program Chairs in advance.

The chairs retain the right to desk-reject any submissions which attempt to disrupt the reviewing process (e.g., attempting prompt injections or crashing PDF viewers with malicious PDFs).

## R0 Triaging

Recent years have seen an increase in submissions to CCS, which reflects a healthy research community and continued scientific progress. More recently, however, the academic research community has also seen an increase in submissions of low quality. While we have increased the size of the Program Committee and continue to consider doing so, expanding it too rapidly risks placing reviewing responsibilities on researchers who have not yet had sufficient opportunities for mentoring.

This year, CCS will trial a triaging process (R0 triaging) shortly after the full paper submission deadline. Papers that clearly fall below the quality bar for CCS will be rejected at this stage (R0 rejected). The criteria are the importance of the contribution to computer security and privacy, novelty, technical rigor, quality of execution, and presentation. The assessment concerns the merits of the paper, irrespective of how it was written.

Alongside the Track Chairs, who are responsible for running their respective tracks, CCS has recruited Associate Track Chairs (ATCs). ATCs are experienced researchers and reviewers who will assess submissions against a common rubric, spending approximately 10–15 minutes per paper. If two ATCs independently recommend rejection, each with at least medium confidence that the paper falls below the quality bar for CCS, the paper will be considered for R0 rejection. ATCs make recommendations; decisions are made by the Track Chairs, in consultation with the Program Chairs when needed. Papers for which this threshold is not met will proceed to regular review, unless otherwise desk-rejected. The usual conflict-of-interest rules apply throughout.

To protect ATCs from possible retaliation and reduce the likelihood of identifying those involved in a particular decision, ATCs may choose to be listed publicly as PC members rather than as ATCs.

Authors of R0-rejected papers will receive a short meta-review explaining the reasons for rejection, based on the rubric and the academic judgment of the ATCs and chairs. R0 decisions will be communicated together with the first-round (R1) notifications.

## Ethical Considerations

Authors are expected to consider the ethical implications and potential societal impact of their work. Papers that raise ethical concerns, such as those involving human subjects, user data, or real-world vulnerability analysis, must include a dedicated "__Ethical Considerations__" section. This section should discuss the balance of risks vs. benefits and the steps taken to minimize potential harm (e.g., responsible disclosure, data anonymization). Note that institutional (IRB/ERB) approval is neither strictly necessary nor always sufficient to demonstrate ethical conduct; we expect authors to reason about the ethics of their work beyond ensuring institutional compliance. For detailed guidance on community standards, we follow the [USENIX Security'26 Ethics Policy](https://www.usenix.org/conference/usenixsecurity26/call-for-papers#ethics). This section does not count toward the page limit and should be placed after the 12-page main content.

## Open Science Policy

This edition of ACM CCS adopts an Open Science policy to strengthen the transparency, reproducibility, and long-term impact of published research. Authors are expected to share the artifacts underlying their results (such as code, datasets, models, scripts, and documentation) whenever legally, ethically, and practically possible.

Each submitted paper **must include an “Open Science” appendix** that:
- Enumerates all artifacts needed to evaluate the paper’s core contributions (e.g., code, datasets, models, configuration files, scripts, documentation, benchmarks).  
- Clearly describes how the program committee can access each artifact during double-blind review (including anonymous URLs or credentials, where applicable). 
- Explicitly justifies any artifact that **cannot** be shared (e.g., due to licensing restrictions, responsible disclosure concerns, safety or privacy of study subjects, or deployment risks if adversarial methods are released prematurely). When full sharing is not possible, authors are encouraged to provide partial, synthetic, or redacted artifacts that still allow reviewers to assess the methodology.
- In case no artifact is needed to evaluate the paper’s core contributions, the authors should state it explicitly.

Artifacts listed in the Open Science appendix are considered part of the submission and will be used in the review process. If a claimed contribution depends on an artifact that is not available and not convincingly justified, reviewers may judge that the contribution cannot be adequately evaluated, which can negatively affect the final decision. The Open Science appendix is treated as an appendix and does not count toward the 12-page limit.

## Providing Artifacts at Submission Time

Artifacts are required for submissions whose contributions fundamentally rely on an implementation, experimental evaluation, system, tool, or dataset, unless their lack of availability is convincingly justified in the Open Science appendix.

All artifacts will be treated with the same strict confidentiality as the manuscript. Access is restricted to those assigned to evaluate the paper, who may use artifacts only for this purpose.

Authors should host artifacts on anonymous hosting services (e.g., <https://anonymous.4open.science>) that do not expose identifying access logs or allow authors to track or fingerprint individual visitors. Authors must ensure that the hosting service preserves anonymity, prevents tracking of reviewers, and keeps the artifacts available and unchanged throughout the review process. Self-managed or easily modifiable hosting solutions that allow tracking or updates must not be used.

For large artifacts that cannot feasibly be hosted anonymously (e.g., datasets > 1 GB), authors may provide a representative subset (such as a “toy” or validation dataset) sufficient to verify the methodology and core claims. In these cases, the Open Science appendix must explain why the full artifact cannot be shared anonymously and describe how the subset preserves the integrity and representativeness of the evaluation.

A three-day grace period is granted for artifacts provided through the anonymous URL registered by the full paper submission deadline. Supplementary material submitted through HotCRP cannot be updated during this period. After the artifact deadline, artifacts must be available at the registered URL and must not be changed. Papers with missing or dubious artifacts at the provided URL, without a convincing justification, or with artifacts updated after the deadline, will be desk-rejected. Artifacts must correspond to the results in the submitted paper; the paper cannot be updated during the grace period.

After acceptance, authors are encouraged to de-anonymize or replace the anonymous links with stable, citable repositories, consistent with the Open Science policy above, and to register their artifacts for optional Artifact Evaluation.

## Optional Artifact Evaluation

Beyond basic availability, ACM CCS offers an **optional Artifact Evaluation (AE)** process to recognize artifacts that are functional and support the reproducibility of the paper’s results.

Authors of accepted papers (including shepherd-approved and minor-revision papers) will have the option to submit their artifacts to the AE Committee for in-depth evaluation. The AEC will assess, as applicable:

- Whether the artifact is functional (e.g., code runs, scripts execute, datasets load).  
- Whether the artifact supports reproducing, within reasonable effort, the key results or claims in the paper.

A separate call for artifacts will be issued after paper acceptance, detailing submission instructions, evaluation criteria, and timelines. Artifacts that successfully pass AE may receive a corresponding recognition (e.g., badges) in the conference proceedings and on the paper’s web page.


## Policy on the Use of Generative AI and LLMs

ACM CCS follows the [ACM Policy on Authorship](https://www.acm.org/publications/policies/new-acm-policy-on-authorship) and the [ACM Peer Review Policy](https://www.acm.org/publications/policies/peer-review) (see also the [Peer Review FAQ](https://www.acm.org/publications/policies/peer-review-faq)).

Under the ACM Policy on Authorship, the use of AI to assist with writing a paper does not require disclosure. Where AI is used in conducting research in ways that bear directly on its conclusions, authors must describe those uses in detail in the methods section, including the use of AI in producing relevant artifacts. AI tools cannot be listed as authors.

We emphasize two principles that apply throughout the submission and review process:

* __Confidentiality.__ Submissions are entrusted to reviewers solely for evaluation. Reviewers must not disclose manuscripts, artifacts, author information, or confidential review material to unauthorized parties, including services that may retain or use such material for their own purposes. Any use of tools must comply with ACM's confidentiality requirements.
* __Accountability.__ Authors are responsible for the accuracy, originality, and integrity of all content in their submissions. Reviewers are responsible for the accuracy, quality, and fairness of their reviews and must exercise their own academic judgment. Papers that fall below the quality bar for CCS will be rejected. Papers containing fabricated references, data, or results may be desk-rejected, and suspected misconduct may be referred to ACM under its publications policies. PC members who fail to provide reviews of adequate quality or breach confidentiality may be removed from the PC.

These principles apply regardless of the tools used. We aim to keep the rules simple so that authors and reviewers can focus on the scientific work and its evaluation.

## Conference Tracks

The ACM CCS Conference features a multi-track format. Each track operates as a separate mini-conference, with its own Track Chairs and Track Program Committee. The overall process is managed by the Program Chairs. By the abstract submission deadline, authors must select one track, which should be the most relevant to the topic of the paper. We understand that some papers might span multiple topics. In specific cases, PC members might be asked to provide reviews for papers outside their track, in an effort to provide the best possible reviews to the authors. In exceptional cases, the chairs may decide to move a paper to another track.

## Program Co-Chairs

<!-- TODO: Confirm 2027 Program Co-Chairs and contact address. -->

## Track Chairs

<!-- TODO: Confirm 2027 tracks, Track Chairs, and contact addresses. -->

<!-- TODO: List Associate Track Chairs who opt to be identified as such; others will be listed as PC members. -->

## Special note for Machine Learning papers submitting to CCS

Machine learning has become pervasive across security and privacy research. To ensure papers are directed to the most appropriate tracks and to clarify what constitutes a good fit for CCS, we provide the following guidelines.

### Categorization of ML-Related Papers

__ML for Security and Privacy Problems:__ If ML is used to solve a security or privacy issue, submit the paper in the track that better aligns with the __primary field of the problem being addressed__, _not_ "Security and Privacy of ML".

_Examples:_

+ [Robust and Reliable Early-Stage Website Fingerprinting Attacks via Spatial-Temporal Distribution Analysis](https://dl.acm.org/doi/pdf/10.1145/3658644.3670272) - uses ML for website fingerprinting, fits the "Privacy and Anonymity" track
+ [Rules Refine the Riddle: Global Explanation for Deep Learning-Based Anomaly Detection in Security Applications](https://dl.acm.org/doi/pdf/10.1145/3658644.3670375) covers a couple of "ML for security" domains, which can be motivated as a fit for the "Network Security" track
+ [Exposing Privacy Risks in Anonymizing Clinical Data: Combinatorial Refinement Attacks on k-Anonymity Without Auxiliary Information](https://arxiv.org/abs/2509.03350) focuses on k-anonymity (Privacy and Anonymity Track)
+ [Analyzing PDFs like Binaries: Adversarially Robust PDF Malware Analysis via Intermediate Representation and Language Model](https://arxiv.org/pdf/2506.17162) is primarily focused on the definition of a more robust malware detection system (Software Security Track)
+ [Securely Training Decision Trees Efficiently](https://dl.acm.org/doi/pdf/10.1145/3658644.3670268), which is primarily focused on privacy-preserving ML with a heavy cryptographic component (Applied Cryptography)

__Security and Privacy of Machine Learning:__ If your work directly addresses the security or privacy of ML itself, the Security and Privacy of Machine Learning track is the right fit.

Relevant work investigates novel attacks (e.g., data poisoning, backdoors, adversarial examples, prompt injection, model inversion, membership inference) or defenses (e.g., attack detection, secure training methods, post-attack forensics) throughout the ML lifecycle under plausible threat models that could occur in practice, not based on unrealistic assumptions or unlikely scenarios.

All papers submitted to this track must provide a threat model that clearly articulates the (i) envisioned attacker(s), (ii) threat surfaces (e.g., system components including but not limited to the underlying machine learning algorithm), (iii) generality (e.g., demonstrating that the attack is not limited to a specific model but generalizes across model architectures or families.), and (iv) practicality of the attack. If a threat model is not applicable, authors should explain why in the paper.

The paper evaluation needs to be linked to the threat model and scenario motivating the paper. Strong submissions produce generalizable contributions such as frameworks for risk assessment, attack patterns that generalize across models, systematic problem characterizations, or principled defenses with clear justification. Papers that present collections of examples or trial-and-error probes, or approaches lacking methodical rigor, will be considered out of scope.

Purely theoretical ML works without actionable security insights are out of scope, as are papers focusing on generic ML properties (e.g., robustness to natural noise) that lack clear security implications.

_Examples of suitable papers:_

+ "[Beowulf: Mitigating Model Extraction Attacks Via Reshaping Decision Regions](https://dl.acm.org/doi/10.1145/3658644.3670267)" - addresses model extraction attacks with practical defense, fits the "Security and Privacy of Machine Learning" Track
+ "[Membership Inference Attacks Against In-Context Learning](https://dl.acm.org/doi/10.1145/3658644.3690306)" - focuses on the privacy of LLMs, fits the "Security and Privacy of Machine Learning" Track
+ "[Membership Inference Attacks as Privacy Tools: Reliability, Disparity and Ensemble](https://arxiv.org/pdf/2506.13972)" focuses primarily on analyzing evaluations of membership inference attacks, and fits the "Security and Privacy of Machine Learning" track.
+ "[Watch Out! Simple Horizontal Class Backdoor Can Trivially Evade Defense](https://dl.acm.org/doi/10.1145/3658644.3670361)" focuses on the security of ML models, proposing a new type of backdoor with a realistic threat model, which fits the "Security and Privacy of Machine Learning" track

## Conflicts of Interest

The conference requires cooperation from both authors and program committee members to ensure a fair review process. For this purpose, authors must report all program-committee members who, in their opinion, have a conflict of interest and therefore may not be able to provide an unbiased review. Mandatory declared conflicts of interest include current or former doctoral advisor/advisee, members of the same institution, close family members, and recent co-authors (within the past 2 years). For any other declared conflict, authors are required to explain the nature of the conflict to Program Chairs and the Track Chairs. The chairs reserve the right to request further explanation and can remove non-mandatory conflicts at their discretion.

Track Chairs are not allowed to submit papers to their own track, but may submit papers to other tracks, subject to the overall limit of 7 papers per cycle.

Program-committee members who have a genuine conflict of interest with a paper, including the Program Chairs, Track Chairs, and Associate Track Chairs, will be excluded from evaluation and discussion of that paper. When all Track Chairs of a track have a conflict, the paper will be handled by the Program Chairs. When a Program Chair is conflicted, the other Co-Chair will be responsible for managing that paper. When both Program Chairs are in conflict, a committee member will be appointed to handle the paper. Program Chairs are not allowed to be authors or co-authors of any submissions.

## Policy for Peer-Review Integrity

All SIGSAC sponsored conferences and workshops are required to follow ACM policies against harassment activities (https://www.acm.org/about-acm/policy-against-harassment) and ACM Code of Ethics and Professional Conduct (https://www.acm.org/code-of-ethics). Also all authors, PC members, and non-PC reviewers are required to follow ACM Publications Policies (https://www.acm.org/publications/policies/toc). Particularly, we require all reviewers to uphold the integrity of the peer review process and avoid any form of conflict of interest (e.g., reviewer collusion rings). Those who violate these policies will be penalized according to ACM policies (https://www.acm.org/publications/policies/penalties-for-publication-violations). If you would like to report a violation, please contact the Program Chairs of the conference or the SIGSAC officers. We are committed to protecting the confidentiality of your communication.

## Withdrawal Policy

Withdrawal of a paper is prohibited at any point prior to the official notification of the final decision (acceptance or rejection) being sent to the authors. By submitting a full paper (beyond the abstract-only stage), authors commit to seeing the submission for that cycle through the full review process; submitting only an abstract does not constitute a submission for this purpose.
 
## Important Dates

| Milestone | First Review Cycle | Second Review Cycle |
| --- | --- | --- |
| Abstract submission deadline | Jan 11, 2027 | Apr 12, 2027 |
| Full paper submission deadline | Jan 15, 2027 | Apr 19, 2027 |
| Online artifact deadline | Jan 18, 2027 | Apr 22, 2027 |
| R0 and R1 rejection notification | TBD | TBD |
| Author rebuttal period | Mar 15–22, 2027 | Jun 21–28, 2027 |
| Author notification | Apr 14, 2027 | Jul 14, 2027 |
| Camera-ready deadline | Jul 5, 2027 | Aug 8, 2027 |

Conference: Oct 11–15, 2027, Atlanta.

<!-- TODO: Confirm conference dates, R1 notification dates, and whether minor revisions remain a separate decision category. -->

## Submission Site

<!-- TODO: Insert confirmed 2027 HotCRP URLs. -->

**Please Note:** The official publication date is the first day of the conference. The official publication date affects the deadline for any patent filings related to published work.


## Community Standards & Anti-Harassment

ACM CCS is committed to promoting diversity and inclusion in our community. If you have suggestions, concerns, or complaints related to biases or sexual harassment, we encourage you to reach out to the Program Chairs. We are committed to protecting the anonymity of such reports and helping to address your concerns. We value your feedback and ideas to help us all build a healthier and more welcoming community.

We encourage the authors to be mindful of not using language or examples that further the marginalization, stereotyping, or erasure of any group of people, especially historically under-represented groups (URGs) in computing. Of course, exclusionary treatment can arise unintentionally. Be vigilant and actively guard against such issues in your writing. Reviewers will also be empowered to monitor and demand changes if such issues arise in your submissions. 

## Agreements

By submitting your article to an ACM Publication, you are hereby acknowledging that you and your co-authors are subject to all [ACM Publications Policies](https://www.acm.org/publications/policies), including [ACM's new Publications Policy on Research Involving Human Participants and Subjects](https://www.acm.org/publications/policies/research-involving-human-participants-and-subjects). Alleged violations of this policy or any ACM Publications Policy will be investigated by ACM and may result in a full retraction of your paper, in addition to other potential penalties, as per ACM Publications Policy.

Please ensure that you and your co-authors [obtain an ORCID ID](https://orcid.org/register), so you can complete the publishing process for your accepted paper. ACM has been involved in ORCID from the start and we have recently made a [commitment to collect ORCID IDs from all of our published authors](https://authors.acm.org/author-resources/orcid-faqs). We are committed to improve author discoverability, ensure proper attribution and contribute to ongoing community efforts around name normalization; your ORCID ID will help in these efforts.

## ACM Open Access

All ACM publications are Open Access. Authors may publish through the ACM Open institutional model or by paying Article Processing Charges (APCs). Authors from institutions not participating in ACM Open may need to pay an APC unless they qualify for a waiver. Please consult the [participating institutions](https://libraries.acm.org/acmopen/open-participants) and the [APC Waivers and Discounts Policy](https://www.acm.org/publications/policies/policy-on-open-access-apc-waivers-and-discounts).

<!-- TODO: Confirm 2027 APC rates and any subsidies. -->
