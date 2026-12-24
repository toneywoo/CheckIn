AI Copyleft Public License (AICPL)
Version 0.3 — Draft
December 2026

This is a discussion draft, not reviewed by counsel, and not legal advice.

Copyright (c) 2026 toneywoo
All content in this repository in which the copyright holder holds rights is
released under version 0.3 (draft) of this License.

[Usage note — not part of the terms]
When adopting this License:
1. Place the full text of one chosen language in the LICENSE file at the
   project root; if both languages are provided, keep both full texts and
   state in the project documentation which text governs (this repository
   uses a root LICENSE pointer with LICENSE.zh.md and LICENSE.en.md).
2. Add to the head of each source file:

    Copyright (c) <year> <holder>
    Licensed under AICPL 0.3 (draft), see LICENSE.

3. Make sure the documentation carries the same notice.


Preamble

This License recognizes the copyright holder's exclusive rights to reproduce,
distribute and adapt the Work, and proposes an exchange on that basis:

    You may reproduce, adapt and distribute the Work;
    but using the Work for training purposes is not within the scope of
    this License's grant.

If you wish to use the Work for training purposes, this License gives you two
paths — obtain a separate written license, or accept the obligations this
License sets for that purpose. The core of the obligation is one sentence:
keep the origin on the books, and pass the same constraints downstream.

This License does not prohibit commercial use, but Training and the model
processing listed in Section 2.7 are not within the default grant. What it
aims to stop is: absorbing the Work whole, closing the door, and then charging
the people who wrote it. This Preamble states purpose only and creates no
independent obligation; the operative terms control.


--------------------------------------------------------------------
Section 1  Definitions
--------------------------------------------------------------------

1.1  "Work" means the code, documentation, data, databases, model weights,
     parameters, adapters, indices and other materials released by the
     Licensor under this License and marked with this License, and adaptations
     thereof. This License grants rights only within the scope the Licensor
     holds or is entitled to grant; rights under this License include
     copyright, sui generis database rights and similar rights. This License
     does not presuppose whether model weights, parameters or other model
     representations constitute works under copyright law, and does not
     exclude rights and remedies available to the Licensor under trade-secret,
     contract or other law.

1.2  "Licensor" means the copyright holder of the Work, or a downstream
     licensor that grants you a license under this License pursuant to
     Section 4.2(B), Section 5.1 or Section 5.2.

1.3  "You" means the natural person, legal person or unincorporated
     organization exercising any right under this License, including:
     (a) Affiliates that control, are controlled by, or are under common
         control with you (Section 1.13);
     (b) employees, agents, contractors, subcontractors, cloud service
         providers and other parties acting in your name or for your
         benefit.
     Acts within the scope of this License performed by these parties,
     including Training, fine-tuning, distillation, evaluation, retrieval
     augmentation, indexing, deployment, caching, distribution or service
     provision, are deemed your acts; you shall ensure that these parties
     comply with this License and be liable for their acts under it, and
     shall cause relevant Affiliates to accept this License or obtain a
     written license under Section 3.1 before they use the Work in their
     own name. Acts performed by an automated system that you or these
     parties deploy, start or control (including pipelines that automatically
     crawl, reproduce, clean, synthesize data, train, fine-tune, distill,
     release or serve) are likewise deemed your acts, and their attribution
     is not changed by the absence of case-by-case human approval.

1.4  "Reproduction" means making copies in any manner, including storage on
     a device, caching, excerpting, extraction, transcoding, tokenization,
     embedding, building datasets, generating indices, and any form of
     fixation for training; for sui generis database rights and similar
     rights, it also includes extraction and re-utilization of all or a
     substantial part of the Work.

1.5  "Training" means causing the Work, in whole or in part, to enter a
     machine learning system in any manner, including pre-training,
     continued pre-training, fine-tuning, alignment, distillation, use as a
     retrieval or indexing corpus, use as an evaluation set, and any
     substantially equivalent process. For the purposes of this License,
     Training includes reproduction for training purposes. Training under
     this License refers to the technical processes above and is not
     premised on any interpretation of them as "learning," "thinking" or
     any anthropomorphic activity.

1.6  "Model Processing Materials" means the Work and its fragments, copies,
     Derived Data Materials, resulting indices and embeddings used, for
     Training or for the model processing listed in Section 2.7, by
     reproduction, extraction, tokenization, vectorization, embedding,
     indexing or caching, or as a system prompt, prompt template, few-shot
     example, agent rule or other prompt.

1.7  "Training Result" means, produced by Training or by model processing
     carried out for Training purposes and attributable to the Work:
     (a) model weights, parameters, adapters, embeddings, indices,
         checkpoints, Derived Data Materials, synthetic data or other model
         representations;
     (b) outputs generated by such model that are substantially similar to
         the Work ("Reproducing Output").
     "Attributable to the Work" in paragraph (a) means that the model
     representation or Derived Data Materials are produced, updated,
     generated or formed through the use of copies of the Work or Model
     Processing Materials, or through Training, and does not require that it
     constitute a derivative work under copyright law or be substantially
     similar to the Work; paragraph (b) remains limited to outputs
     substantially similar to the Work. Content produced using only general
     model capabilities with no source relationship to the Work and without
     use of its copies or Model Processing Materials is not a Training
     Result.
     A third-party model or system that is merely evaluated,
     retrieval-augmented, indexed or served by a knowledge base using the
     Work, without the Work's expression entering its weights, parameters or
     other attributable representations, is not a Training Result; such use
     is governed by Section 1.8 and Section 4.7.
     Evaluation reports, metric tables, leaderboards, analysis articles and
     their summaries are not in themselves Training Results; however, where
     they contain substantial portions of the Work, Derived Data Materials,
     indices, embeddings, checkpoints, prompts, retrieval snapshots or other
     executable processing materials, those parts remain subject to this
     License, and Reproducing Outputs are governed by Section 4.6.

1.8  "Affected Service" means a service providing retrieval augmentation, a
     knowledge base, agent, model service or other interactive use to others
     using Model Processing Materials or a Training Result. Where a
     third-party model or system forms part of the service, this License
     applies only to the service's use of the Work; that third-party model or
     system is not a Training Result, and this License does not require its
     weights, parameters or source code to be opened; however, where an
     index, knowledge base, adapter, checkpoint, retrieval pipeline or model
     service that you actually deliver or provide externally cannot be fully
     reproduced without base-model weights, data, interfaces, keys or
     server-side environments that recipients cannot lawfully obtain or whose
     original licenses do not permit the uses under this License, it may not
     be provided externally under Path B unless you obtain a separate written
     license under Section 3.1.

1.9  "Distribute" means providing copies of, access to, or interactive use
     of the Work, an adaptation or a Training Result to others in any form,
     including making it available to the public for interactive use over a
     network.

1.10  "Corresponding Materials" means the minimal set necessary for the
     Training Result to be understood, verified and modified, including:
     model architecture and configuration, training code, key
     hyperparameters, data processing and cleaning pipeline, a list of
     training data sources (identifying the Work and its location), the
     checkpoints on which Training relied, and derived data, Derived Data
     Materials, datasets, indices, retrieval snapshots and annotation
     materials necessary for using, modifying or verifying the Training
     Result, retrieval results or service behaviour. Corresponding Materials
     are provided under Section 4.2(D); any part that is also a deliverable
     component or a component required for Full Reproducibility under
     Section 1.12 shall still be made publicly available under
     Section 4.2(C).

1.11  "Disclose" / "Disclosure" means the public statement made under
     Section 3.3.

1.12  "Full Reproducibility" is assessed with respect to the Training Result
     itself (including deliverable components such as model weights,
     parameters, adapters, indices, knowledge bases and Derived Data
     Materials) and means that a recipient can independently load, run and
     modify the Training Result and, under the same or an identifiable model
     version, inputs, parameters, random seeds, retrieval snapshot and
     publicly documented runtime environment, obtain substantially the same
     model functionality, behaviour and outputs as provided by the
     distributor, without depending on the distributor, the Licensor or any
     third party to separately provide undisclosed weights, parameters, data
     needed for operation or retrieval, access permissions, keys, server-side
     processing or other authorization.
     This Section does not require the recipient to re-execute the training
     process from the original training corpus or to reproduce the training
     process itself; the distributor's obligation to provide Corresponding
     Materials under Section 4.2(D) is not limited by this sentence. For a
     Training Result consisting of model weights, parameters, adapters or
     other model representations, Full Reproducibility requires at least
     that the recipient obtain weights, parameters and other necessary
     components sufficient to independently load, run and achieve all
     functionality of the result; providing only partial weights, incremental
     weights or fragments that depend on undisclosed parts does not
     constitute Full Reproducibility. Non-material differences caused by
     randomness, hardware, inference framework, quantization or version
     differences that can be explained or eliminated by random seeds,
     parameters, environment description, retrieval snapshot or other
     reasonable means do not constitute a failure of Full Reproducibility;
     however, functionality or differences maintained through undisclosed
     server-side processing, hidden data, additional keys or unobtainable
     components still do not constitute Full Reproducibility. Full
     Reproducibility is assessed for the Training Result as a whole and is
     not determined by splitting off individual weight modules,
     functionality or contributions; a recipient that cannot obtain any
     weights, parameters or other components necessary to achieve all
     functionality of the Training Result (including the base-model weights
     on which the Training Result relies) does not have Full Reproducibility.
     A required component does not constitute an obstacle if the recipient
     can lawfully obtain it from a public source and its original license
     permits the uses under this License; such components remain provided
     under their original licenses and are not changed by this License, and
     their existing attribution, acceptable-use, scale-threshold or similar
     conditions are not treated as stricter restrictions added by the
     distributor under Section 5.1(c) and do not by themselves exclude
     Path B, provided the recipient can lawfully obtain them and use them for
     the lawful use, modification and redistribution of the Training Result;
     where a Training Result is provided only as a hosted service or
     interface, without enabling the recipient to obtain a loadable copy,
     Full Reproducibility is not met. As to Derived Data Materials, Full
     Reproducibility means that a recipient can lawfully obtain the Derived
     Data Materials and continue to process, use or distribute them, and can
     reproduce their content, processing results and the processing pipeline,
     configuration and source information necessary therefor, without
     depending on the distributor to separately provide undisclosed data or
     processing environments; delivering only retrieval results, partial
     samples, interfaces or services does not constitute Full
     Reproducibility.

1.13  "Affiliate" means an entity that controls, is controlled by, or is
     under common control with you. "Control" means directly or indirectly:
     (a) holding a majority of voting rights, or a majority of the seats on
         the board of directors or similar body;
     (b) determining the entity's management, finances or policies by
         agreement, charter, equity, nominee arrangements, entrusted
         operation, VIE structure or otherwise; or
     (c) through minority equity plus veto rights, intellectual-property or
         data licensing, technology licensing, revenue arrangements or
         otherwise, actually determining or holding a veto over the entity's
         management, finances, technology, training data, model weights,
         deployment or service decisions.

1.14  "Derived Data Materials" means datasets, subsets, annotations, rules,
     templates, vectors, embeddings, indices, snapshots, caches, synthetic
     samples, evaluation sets, configurations, metadata or source lists
     formed by cleaning, filtering, deduplicating, translating, rewriting,
     summarizing, annotating, extracting, aggregating, classifying,
     synthesizing, tokenizing, vectorizing, embedding, indexing, generating
     retrieval snapshots or building knowledge bases from the Work, its
     copies, Model Processing Materials or retrieval results. Derived Data
     Materials are subject to this License where they are produced by such
     processing using the Work, its copies, Model Processing Materials or
     retrieval results, regardless of whether they constitute a derivative
     work, a database-right subject matter or are substantially similar to
     the Work. Facts, ideas or methods independently formed without using
     the Work, its copies or Model Processing Materials are not Derived Data
     Materials. Where Derived Data Materials are controlled by copyright,
     database rights or other statutory rights, the application of this
     License to them operates as a condition of the license; where they are
     not controlled by such rights, it operates as a contractual obligation
     owed to parties that accept this License and does not by itself create
     a rights burden on third parties that have not accepted this License.

1.15  "Data Processor" means a party carrying out the processing referred
     to in the preceding Section; "Data Distributor" means a party providing
     Derived Data Materials, datasets, indices, knowledge bases or model
     processing capabilities to others by sale, license, sharing, hosting,
     API, retrieval interface, knowledge-base or model service or otherwise.
     A Data Processor or Data Distributor acting in its own name is "you"
     under Section 1.3; one acting on instructions or for the benefit of
     another is governed by Section 1.3(b).

1.16  "Source of Data Rights" means, other than the Licensor, a person that
     under law has rights in, or authority to dispose of, specified content
     of the Work, personal information, datasets, Derived Data Materials or
     other materials; a personal-information subject only as to their own
     personal information.


--------------------------------------------------------------------
Section 2  Scope of grant; training is not licensed
--------------------------------------------------------------------

2.1  Subject to compliance with this License, the Licensor grants you a
     worldwide, royalty-free, non-exclusive license to reproduce, adapt and
     distribute the Work and adaptations thereof, except as provided in
     Section 2.2, Section 2.7 and Section 3.

2.2  The reproduction license granted by this License does not include
     reproduction for training purposes. Unless a separate written license is
     obtained under Section 3.1 or a license is obtained under Section 3.2,
     any act of reproducing, adapting or otherwise using the Work for
     training purposes falls outside the scope of the grant;
     whether it constitutes infringement is determined by applicable law.

2.3  If you enter into a separate written license under Section 3.1, that
     license governs; otherwise this License accepts no other modification
     or supplement. This Section means that the terms of this License may
     not be added to, deleted from or varied in respect of a work released
     under this License; the copying, distribution, quotation, commentary,
     teaching and modification of the license text itself permitted by
     Section 8.2 are not restricted by this Section.

2.4  This License grants no trademark, trade name or patent rights.

2.5  No retroactive effect; adoption. This License binds only the Work
     released and marked under this License (Section 1.1). It does not
     automatically apply to or amend works previously released under GPL,
     MIT, BSD, Apache, CC or any other license; existing terms and
     conditions remain in force unless the copyright holder or an
     authorized successor chooses to adopt this License within the scope
     of its authority. Adoption reaches only versions released on or after
     the date of adoption and their subsequent revisions; it does not reach
     versions previously released under the old license and does not affect
     rights already obtained under the old license. For works without
     versions (such as a single document or dataset), the adoption date
     stated in the marking governs; if none is stated, the date the marking
     first became accessible governs. Adoption by a
     multi-contributor work requires the
     necessary consent of the rights holders able to license that work;
     whether an existing project adopts this License is for the rights
     holders able to license that work to decide. This License is not
     GPL-compatible.

2.6  Effect of marking. The license effect of a marking under this License
     extends only to a marking made by a person entitled to release the
     work under this License, within the scope of its authority. A marking
     made without authority produces no license effect under this License
     and grants the marking party no rights; this Section does not affect
     the rights of the true rightsholder under the prior license or law.

2.7  Model processing, prompts and caching. The reproduction, adaptation and
     distribution license granted by Section 2.1 does not cover the
     following model processing unless a separate written license is
     obtained under Section 3.1; where the conduct constitutes Training
     under Section 1.5, you may instead choose Path B and obtain a Training
     license under Section 3.2; model processing that does not constitute
     Training is not eligible for Section 3.2:

     (a) using all or a substantial part of the Work for training,
         fine-tuning, distillation, alignment, evaluation, retrieval
         augmentation, vector indexing, knowledge-base construction,
         synthetic-data generation, or other processing aimed at model
         capability; retrieval augmentation, vector indexing, knowledge-base
         construction and evaluation constitute Training under Section 1.5,
         subject to Sections 4.2 and 4.5; synthetic-data
         generation does not by itself constitute Training, but use of the
         generated synthetic data for Training does; except as exempted
         below in this Section;

     (b) using the Work as a system prompt, fixed instruction, prompt
         template, few-shot example, agent rule, built-in product prompt,
         or a component of a model service used to supply instructions,
         examples, context or fixed knowledge to a model;

     (c) persistent caching, reproduction, storage, tokenization,
         embedding, indexing, or creation of searchable copies for the
         foregoing purposes.

     A natural person making necessary copies for that person's own
     reading, retrieval, commentary or teaching, or for asking a one-off
     question to a model, including temporary reproduction, tokenization,
     vectorization and caching within a single session to answer such a
     one-off question, does not constitute model processing under this
     Section and is not deemed Training under Section 1.5 and does not
     trigger the Training license obligations in Section 3; however, this
     sentence does not apply where the Work is provided to others through a
     model service, retrieval
     augmentation, knowledge base, agent, or built-in product feature.
     Temporary caching, logs and backups necessary for normal
     transmission, browsing, security, billing, troubleshooting or
     disaster recovery, and not used for the model purposes above, do not
     breach this Section.

2.8  Scope of authorization for Derived Data Materials. The license granted
     by Section 2.1 does not cover reproducing, extracting, processing,
     storing, indexing, embedding, distributing, selling, providing access
     to or reselling Derived Data Materials for Training, fine-tuning,
     distillation, evaluation, retrieval augmentation, vector indexing,
     knowledge-base construction, model service, fixed prompts, persistent
     caching or other model processing. Obtaining the Work, a data copy, a
     dataset, an index, API access or retrieval results does not by itself
     grant rights to Training, fine-tuning, distillation, evaluation,
     retrieval augmentation, knowledge-base construction, model service,
     sublicensing or API resale.
     Processing, distributing or providing Derived Data Materials for
     Training purposes is governed by Section 2.7; where it constitutes
     Training under Section 1.5 or processing carried out for Training
     purposes, you may choose Path B and assume the obligations under
     Sections 3, 4 and 5; where the Derived Data Materials provided or their
     processing chain cannot be fully reproduced, you may not proceed under
     Path B and shall obtain a separate written license under Section 3.1 or
     stop the relevant conduct.


--------------------------------------------------------------------
Section 3  Two paths to training, and disclosure
--------------------------------------------------------------------

3.1  Path A (separate agreement). You may enter into a separate written
     license agreement with the Licensor on terms agreed between you. Unless
     that written license expressly provides otherwise, its scope does not
     extend to the licensee's Affiliates, contractors, subcontractors, cloud
     service providers, other parties acting on its behalf, API resellers or
     sublicensees, nor to assignees or successors by corporate reorganization
     or bankruptcy; absent express provision, no sublicense, API resale or
     assignment is permitted.

3.2  Path B (comply with this License). Without a separate agreement, you
     may choose to fully perform the obligations in Section 3.3, Section 4
     and Section 5.
     If you choose Path B, you obtain a license to use the Work for Training
     purposes from the date Training begins, subject to full performance of
     those obligations. If you fail to perform, or fail to perform by the
     deadline or before the time required in Section 3.3, Section 3.5,
     Section 4 or Section 5, the license terminates automatically
     (Section 6.1) upon expiry of that deadline or upon that distribution or
     external provision of services. Training and use carried out while the
     license was in effect before termination are not retroactively
     invalidated, but liability for the period of non-performance is not
     excused; where Section 3.6 applies, the license is deemed never obtained.
     Where the Work's substantive contribution is inseparable from base-model
     weights, indices, model service environments or other components that
     cannot lawfully be provided and are necessary to load, run or modify the
     Training Result, or you cannot enable recipients to achieve Full
     Reproducibility of the Training Result (Sections 1.12 and 4.2), you may
     not begin or continue the relevant Training or model processing under
     Path B; you shall obtain a separate written license under Section 3.1 or
     stop the relevant conduct; whether Training or use already carried out
     constitutes infringement is determined under applicable law. Materials
     existing only as training corpora, cleaning pipelines or training
     records and not being components necessary for Full Reproducibility are
     not governed by the preceding sentence on not beginning or continuing
     under Path B, but the provision of Corresponding Materials remains
     subject to Section 4.2(D). As to Derived Data Materials, where those
     materials or their processing pipeline and source lists cannot be
     provided in full, or the data or components they rely on cannot lawfully
     be obtained, you likewise may not process, distribute or provide them
     under Path B.
     Where you know or should know that the above conditions cannot be met,
     or upon notice from the Licensor, you shall immediately stop any new
     Training, fine-tuning, evaluation, indexing, caching, data processing,
     reproduction, distribution and external provision of services; until
     you obtain the necessary authorizations, lawful substitute materials or
     a written license under Section 3.1, you may not continue to use any
     Training Result, Model Processing Materials, Derived Data Materials or
     Affected Service already formed. Weights, Derived Data Materials,
     indices, logs and the like already formed may be retained only for
     backup, evidence or compliance with legal obligations, and the records
     required under Section 3.5 shall be kept; they may not be used for
     Training, distribution, external services or other model processing.
     Where legal prohibition, third-party rights or objective impossibility
     prevents cure, the reinstatement in Section 6.2 does not apply.

3.3  Disclosure obligation. A licensee under Path B shall complete
     disclosure, publicly, freely and in a searchable manner, by the earlier
     of:
     (i) thirty (30) days after completion of Training (including completion
     of the relevant processing where the Work is used only as an evaluation
     set, retrieval or indexing corpus, or knowledge base); and (ii) before
     any distribution or external provision of the Training Result. The
     disclosure shall include:
     (a) whether the Work was used; the version, commit or snapshot
         identifier used;
     (b) the Work's share in the training data, expressed as a range or
         band;
     (c) the stages in which the Work was used (pre-training, fine-tuning,
         alignment, distillation, retrieval, evaluation, data processing,
         indexing or knowledge-base construction);
     (d) the type and scale of the Training Result, Derived Data Materials or
         Affected Service (parameter scale, training method, release or
         provision method).

3.4  Disclosure may not be refused in whole on grounds of trade secrets,
     third-party confidentiality obligations or other contracts. You shall
     disclose, to the maximum extent permitted by law, personal information
     obligations, third-party contracts and confidentiality obligations, by
     inventory, range, band, summary or redacted materials, and explain the
     specific legal obstacle and why the full text cannot be provided. Where
     disclosure is entirely prohibited by law or contract and the obstacle
     cannot be removed by anonymization, aggregation, further authorization
     or lawful substitute data, you may not continue the relevant Training,
     distribution or external provision of services; you shall stop the
     relevant conduct, obtain the necessary authorization, or obtain a
     separate written license under Section 3.1.

3.5  Records. A licensee under Path B, and any distributor of a Training
     Result under Section 4, shall keep internal records sufficient to
     verify the disclosure under Section 3.3 and performance of the
     obligations under Sections 4.2 and 4.5 (data sources and source lists,
     version identifiers, training, processing or use logs, deletion or
     withdrawal records, or summaries thereof) for not less than five (5)
     years from completion of Training (or completion of the relevant model
     processing), and provide a summary of those records upon a reasonable
     request by the Licensor.

3.6  A license obtained willfully by false disclosure, concealment of use,
     or refusal to provide verifiable records is void and deemed never
     obtained. A disclosure defect caused by negligence that is cured within
     thirty (30) days after notice is not subject to this Section.

3.7  Anti-circumvention. You may not, through affiliates, subsidiaries,
     parent entities, subcontracting, joint ventures, cloud services, model
     hosting, API resale, data cleaning, format conversion, renaming or
     splitting data, providing only an API or retrieval results, asset
     transfers, corporate reorganization or other arrangements, cause the
     actual trainer, processor, distributor, controlling party, beneficiary
     or service provider to escape the constraints of this License. Normal
     downstream distribution under Section 5 where recipients are bound by
     this License does not constitute circumvention. An arrangement in
     breach of this Section neither suspends the application of this License
     to you nor makes the relevant conduct licensed.

3.8  Withdrawal, deletion and cessation of provision. Where the Licensor or
     a Source of Data Rights lawfully requires deletion, withdrawal,
     cessation of processing or cessation of provision of specified content,
     Derived Data Materials, indices, retrieval snapshots or related
     services, you shall, to the extent permitted by law and technically
     feasible, stop new processing, Training, index updates, cache use,
     distribution and external services provided using such materials in
     respect of the relevant content, and delete, isolate or return the
     relevant materials; where retention is genuinely necessary for backup,
     evidence or compliance with legal obligations, the retained materials
     may not continue to be used for Training, retrieval augmentation, model
     services or other model processing. Where deletion, isolation or return
     is impossible because of personal information, third-party rights or
     legal prohibition, no exemption arises; you shall obtain the necessary
     authorizations or provide lawful substitute materials, and where such
     materials are necessary for Full Reproducibility, stop the relevant
     Path B conduct. The obligation under this Section to stop Training,
     distribution or external services is limited to the relevant content,
     materials, indices, retrieval snapshots or services to the extent they
     are necessary for Full Reproducibility under Section 1.12; where after
     deletion, isolation, return or lawful substitution the recipient can
     still fully reproduce the Training Result, the obligation under
     Section 3.2 to stop the entire Training Result or service is not
     triggered; where the materials remain necessary for Full Reproducibility
     and cannot lawfully be provided, Path B does not hold and Sections 3.2
     and 4.2 apply.


--------------------------------------------------------------------
Section 4  Treatment of Training Results
--------------------------------------------------------------------

4.1  You may use a Training Result produced under Path B internally, but
     may not distribute it or provide services externally in violation of
     this Section.

4.2  A distributor of a Training Result (excluding Reproducing Outputs
     under Section 1.7(b)) must make the Training Result fully reproducible
     (Section 1.12), and shall perform all of the following obligations:
     (A) retain the Work's copyright notice, license notice and source
         attribution, and indicate the Work's location, use or citation in
         the Training;
     (B) license the Training Result to recipients under the same terms of
         this License, so that they remain bound by this License upon
         further distribution; partial, split or differently conditioned
         licensing of the same Training Result does not satisfy this item;
     (C) make the Training Result publicly available in a free and
         searchable manner, including model weights, parameters and other
         necessary materials sufficient to enable recipients to
         independently load, run, modify and reproduce all functionality of
         the Training Result; where the Training Result is
         Derived Data Materials, provide those Derived Data Materials and the
         processing pipeline, configuration and source lists necessary to
         reproduce them;
         providing only an adapter, API, hosted service, incremental
         weights, demo site, configuration summary, training logs, partial
         weights, partial samples, retrieval results or other fragment that
         depends on the distributor or a third party separately providing
         undisclosed parts, or failing to provide together all materials
         needed for Full Reproducibility, does not satisfy this item; nor
         does it satisfy this item where the Work's substantive contribution
         is inseparable from base-model weights, indices, model service
         environments or other components that cannot lawfully be provided
         and are necessary for Full Reproducibility;
     (D) provide the Corresponding Materials or a path to obtain them; where
         the Corresponding Materials involve personal information,
         third-party confidential information or others' rights, they may be
         provided in redacted, summarized, banded or confidential-review
         form, and any part that genuinely cannot be provided is governed by
         Section 3.4; however, such restricted forms apply only to
         Corresponding Materials that are not deliverable components or
         components required for Full Reproducibility under Section 1.12.
         Components that are deliverable components enabling the Training
         Result to be loaded, run and modified, or that are required for
         Full Reproducibility, shall be made publicly available under
         Section 4.2(C) and may not be replaced by redaction, summary,
         banding or confidential review; where they cannot be made publicly
         available, Path B does not hold. This License does not require the
         original training corpus unrelated to Full Reproducibility to be
         opened; derived data, datasets, cleaning pipelines or annotation
         materials that are not delivered as the Training Result and are
         provided only as Corresponding Materials do not by themselves make
         Path B unperformable merely because they are provided only in
         restricted form. Where a component required for
         Full Reproducibility cannot be made publicly available because of
         personal information, third-party rights, trade secrets or legal
         prohibitions, no exemption arises; you shall obtain a separate
         written license under Section 3.1 or stop the relevant conduct.
     When distributing a Training Result under this Section, you must be
     able to make it fully reproducible by recipients and be entitled to
     make the grants above. This License does not obtain or provide for you
     any rights of third parties in models, data, code, trademarks, patents,
     personal information or trade secrets, and the Licensor is not obliged
     to obtain such rights for you; the absence of such rights does not
     reduce or excuse your obligations under this Section. If you cannot
     make the Training Result fully reproducible by recipients, or cannot
     lawfully perform these items, the condition for obtaining a license
     under this License is not met, and you may not distribute the Training
     Result or provide related services externally under Path B; you shall
     stop the relevant conduct, obtain the necessary rights, or obtain a
     separate written license under Section 3.1. Arrangements such as using
     affiliates, tiered licensing, split or staged releases, delivering only
     adapters or incremental weights, providing only an interface or hosted
     service, or any other arrangement that prevents recipients from
     achieving Full Reproducibility, are deemed a failure to perform this
     Section. Where the Work's substantive contribution is inseparable from
     base-model weights, indices, model service environments or other
     components that cannot lawfully be provided and are necessary to load,
     run or modify the Training Result, or providing only an adapter, API,
     hosted service, configuration summary, training logs or partial weights
     is insufficient to enable recipients to achieve Full Reproducibility of
     the Training Result, you may not distribute or provide the Training
     Result externally under Path B; you shall obtain the necessary
     third-party authorizations, provide lawful substitute materials, or
     obtain a separate written license under Section 3.1, and Section 3.2 on
     not continuing the relevant Training or model processing applies. The
     limitation in Section 1.1 on the scope of rights limits only the grant
     made by the Licensor and does not reduce your obligations under this
     Section.

4.3  Verbatim quotation of limited passages for citation, commentary,
     teaching or news reporting is not Training and does not constitute
     distribution of a Training Result; bulk copying under the guise of
     citation, use for the purposes listed in Section 2.7, or substitution
     for the original Work is not covered by this Section.

4.4  Uniform obligations; no tiers. This version creates no
     lower-obligation tier and does not grade obligations by the Work's
     contribution to the Training Result. Every Training Result (including
     Derived Data Materials) — whether the Work serves only as an evaluation
     set, retrieval or indexing corpus, a component of training data, a
     significant source of contribution or the primary source of capability,
     and regardless of share, or whether it can be separated into
     independent adapters, modules or weights — when distributed externally
     or provided as an Affected Service is subject to all items of Section
     4.2 and Section 5.2 and must satisfy Full Reproducibility under Section
     1.12; no party may claim a lower obligation or exemption from any item
     of Section 4.2 on the ground of small contribution, low share, use for
     evaluation, retrieval or indexing, or separability of modules.
     Recipients obtain the same baseline rights under this License. Any
     lower-obligation version shall be released separately and shall not
     operate as an exception within this License. This paragraph applies
     only to what constitutes a Training Result under Section 1.7; an
     evaluation report, metric table, leaderboard or analysis article does
     not itself become a Training Result merely because the Work served as an
     evaluation set, but where it contains Derived Data Materials, indices,
     retrieval snapshots or other executable processing materials, those
     parts remain subject to this License.

4.5  This Section applies to every Training Result (including Derived Data
     Materials). A Training Result produced through fine-tuning, through the
     use of adapters, through distillation, through synthetic data, through
     data cleaning, annotation, format conversion, renaming or splitting
     data, or through retraining on data generated by another model, or
     provided downstream through weights, data or services, remains subject
     to this Section; its distributor or service provider remains a
     distributor for the purposes of Section 4. No party may reduce, split
     or evade the obligations under Section 4.2 or Section 5.2 through
     retraining, fine-tuning, adapters, distillation, synthetic data, data
     cleaning, annotation, format conversion, renaming or splitting data,
     split releases, entity substitution or other arrangements; for the
     purposes of this Section, the carrier used to pass on the relevant
     capability or expression does not affect attribution of the obligation.

4.6  Reproducing Outputs fall outside the license granted by this License;
     a distributor of Reproducing Outputs shall retain the Work's source
     attribution. Section 4.2(B)(C)(D) and Section 5.2 do not apply to
     Reproducing Outputs themselves; however, using Reproducing Outputs for
     retraining is subject to Section 4.5. This Section only determines the
     status of Reproducing Outputs themselves and does not affect the
     application of Section 4.7. A party providing others, through a model
     service, chat interface, agent, retrieval augmentation or other
     interactive means, with the ability to generate Reproducing Outputs is
     providing an Affected Service under Section 1.8; even if it returns only
     text and delivers no weights, index, knowledge base or training data, it
     must still satisfy Full Reproducibility under Section 1.12 and Section
     4.2 applies under Section 4.7, and it may not evade this by "providing
     only outputs." Distributing Reproducing Outputs by way of articles,
     reports, datasets or other non-interactive means is governed by this
     Section. The Licensor may still assert rights under copyright law.

4.7  Obligations for Affected Services. A party providing an Affected Service
     to others using Model Processing Materials, Derived Data Materials or a
     Training Result shall:
     (A) disclose under Section 3.3;
     (B) retain the Work's copyright notice, license notice and source
         attribution, and state in the service interface, documentation or
         model card that the Work is used for retrieval, knowledge base,
         prompt or other purposes;
     (C) keep downstream recipients or redistributors of the Training
         Result, Derived Data Materials, index, knowledge base or service
         bound by this License; an end user who merely receives Reproducing
         Outputs is governed by Section 4.6;
     (D) not use technical measures to prevent others from exercising the
         rights granted by this License.
     Path B applies only to processing that constitutes Training under
     Section 1.5, including retrieval augmentation, vector indexing,
     knowledge-base construction, evaluation, fine-tuning and distillation;
     fixed prompts, system instructions, model context, persistent caches and
     other model processing that do not constitute Training may only be used
     under a separate written license obtained under Section 3.1, and may not
     proceed under Section 3.2 or Path B.
     Where a third-party foundation model or system included in the service
     is not itself a Training Result, this License does not require its
     weights, parameters or source code to be opened; however, where an
     index, knowledge base, adapter, checkpoint, retrieval pipeline or model
     service that you actually deliver or provide externally cannot be fully
     reproduced without base-model weights, data, interfaces, keys or
     server-side environments that recipients cannot lawfully obtain or whose
     original licenses do not permit the uses under this License, it must
     still satisfy Full Reproducibility under Section 1.12 and Section 4.2
     applies; where Full Reproducibility cannot be achieved, the service may
     not be provided externally under Path B, and you shall obtain a separate
     written license under Section 3.1 or stop the relevant conduct. This
     Section does not create a lower-obligation track independent of Section
     4.2.


--------------------------------------------------------------------
Section 5  Passing terms downstream
--------------------------------------------------------------------

5.1  When you distribute the Work or an adaptation, you shall license the
     Work or adaptation to recipients under this License and:
     (a) retain all copyright and license notices;
     (b) include the full text of this License, or a stably retrievable
         copy of it;
     (c) not impose restrictions that conflict with this License or are
         stricter than this License;
     (d) where the Work is substantially modified, mark the changes and the
         date of modification at the modified places or in a change list,
         so that the adaptation can be distinguished from the original.

5.2  When you distribute a Training Result (including Derived Data Materials,
     other than Reproducing Outputs, which are governed by Section 4.6), you
     shall ensure that recipients remain bound by this
     License on further distribution, by including this License and
     requiring compliance through your license terms; the conditions in
     Section 4.2 on Full Reproducibility and the source of rights apply to
     this Section. Distributing Derived Data Materials, datasets, indices or
     retrieval snapshots, or providing Derived Data Materials through APIs,
     retrieval interfaces or knowledge-base services, is subject to this
     Section; you may not evade it by changing formats, renaming, splitting
     sales, or providing only an API or retrieval results. A recipient that
     obtains only a data copy or access permission does not by that alone
     obtain rights to Training, fine-tuning, distillation, evaluation,
     retrieval augmentation, model service, sublicensing or API resale;
     those uses require a written license under Section 3.1 or full
     performance under Path B. You may not limit the scope passed to
     recipients or excuse your obligations under this Section on the ground
     that you hold rights in only part of the Training Result or Derived Data
     Materials, lack third-party authorization, or rely on split licensing.

5.3  You may not use technical measures (access controls, license keys,
     use restrictions, etc.) to prevent others from exercising the rights
     granted by this License.


--------------------------------------------------------------------
Section 6  Termination and remedies
--------------------------------------------------------------------

6.1  If you violate any provision of this License, all licenses granted to
     you terminate automatically upon the violation, without notice. The
     Licensor may notify you after termination; notice does not affect the
     termination taking effect from the date of violation.

6.2  For a first violation that is not willful, the license is reinstated
     upon cure and proof of cure within thirty (30) days after notice;
     conduct before cure is not excused by the cure. This Section does not
     reinstate the license where legal prohibition, third-party rights or
     objective impossibility prevents obtaining the necessary authorizations,
     providing lawful substitute materials or achieving Full Reproducibility;
     the stop obligations in Section 3.2 apply in that case.

6.3  After termination, continuing to reproduce, adapt or distribute the
     Work, an adaptation, a Training Result or Derived Data Materials is
     unlicensed, and the Licensor may seek injunctive relief, damages and
     other remedies under copyright law and other laws.

6.4  Termination does not affect the Licensor's right to claim liability
     for violations that have already occurred.

6.5  A license you lawfully obtained under this License is not affected by
     an upstream party's violation of this License, provided that you
     yourself have not violated this License.

6.6  Where an upstream party is deemed never to have obtained a license
     under Section 3.6, the Licensor is deemed to have granted the necessary
     license under Section 4.2(B) or Section 5.2 to a good-faith recipient
     (one that does not know and is not grossly negligent as to that
     circumstance), limited to the Work and related rights the Licensor is
     entitled to license; this Section does not affect any rights of a third
     party in its models, data, code, patents, trademarks, personal
     information or trade secrets. The Licensor shall not assert infringement
     claims against that recipient for use within the scope of that prior
     authorization. After receiving notice, the recipient shall stop further
     distribution and provide the verifiable records that it holds or can
     obtain equivalent to Section 3.5; this Section does not apply to further
     distribution after such notice.


--------------------------------------------------------------------
Section 7  No warranty; limitation of liability
--------------------------------------------------------------------

7.1  The Work is provided "as is," without any express or implied warranty,
     including but not limited to merchantability, fitness for a particular
     purpose and non-infringement.

7.2  To the maximum extent permitted by law, the Licensor is not liable for
     any direct, indirect, special, incidental or consequential damages
     arising from use of the Work.

7.3  The text of this License and the project's charter, analysis, open
     questions and other documents are for discussion only and do not
     constitute legal advice or compliance guidance. Anyone adopting this
     License or relying on those documents should obtain independent legal
     advice; the project maintainers, contributors and drafter are not
     liable for consequences of adoption or reliance.


--------------------------------------------------------------------
Section 8  Draft status, versions and miscellaneous
--------------------------------------------------------------------

8.1  This License is draft version 0.3, not reviewed by counsel and not
     legal advice; adopters assume all risk.

8.2  The text of this License itself may be freely copied, distributed and
     modified for purposes of adoption, citation, commentary, teaching or
     modification; a modified version shall be identified as modified and
     shall not be presented as the official AICPL text. The free-use
     arrangement in this Section does not apply to use of the License text
     for Training, model services, retrieval augmentation, knowledge
     bases, fixed prompts or other model processing under Section 2.7,
     except for copies necessary for adoption, citation, commentary,
     teaching, modification, personal reading, retrieval or one-off
     questions, and temporary caching necessary for normal transmission or
     operation.

8.3  Matters left open for later versions include: whether to release
     separate lower-obligation versions graded by use scenario or
     contribution and their metrics; whether license fees or other
     consideration must be disclosed; the delivery format and list standards
     for derived data, indices and cleaning pipelines necessary for
     reproduction; dispute resolution and jurisdiction.

8.4  Amendments are made by the project maintainers through a public
     discussion process; released versions remain valid.

8.5  If any provision is held invalid or unenforceable, the validity of the
     remaining provisions is unaffected.
