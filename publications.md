---
layout: post
title: Publications

# TO ADD A NEW PUBLICATION:
# Add a new entry to the beginning of the list below
# New entry must have authors, title, venue, url and abstract key/values

papers:

---

{% include publications-template.html items=page.papers %}

<ul> 
<li>
<div style="text-align: justify">
<a href="https://conf.researchr.org/details/ease-2026/ease-2026-posters-and-vision/1/Evaluation-of-LLM-Based-Software-Engineering-Tools-Practices-Challenges-and-Future">Evaluation of LLM-Based Software Engineering Tools: Practices, Challenges, and Future Directions</a>
<br><i>Utku Boran Torun, Veli Karakaya, Muhammad Ali Babar, Eray Tüzün</i>
<br> the International Conference on Evaluation and Assessment in Software Engineering (EASE 2026-Posters and Vision Track)
<br><button data-toggle="collapse" data-target="#demo83">See Abstract</button><br>

            <div id="demo83" class="collapse">
            Context:
Large Language Models (LLMs) are increasingly embedded in software engineering (SE) tools, powering applications such as code generation, automated code review, bug triage, and developer assistance. As these LLM-based AI4SE systems transition from experimental prototypes to widely deployed tools, the question of what it means to evaluate their behavior reliably has become both critical and unanswered. Unlike traditional SE or machine learning systems, LLM-based tools often produce open-ended, natural language outputs, admit multiple valid answers, and exhibit non-deterministic behavior across runs. These characteristics fundamentally challenge long-standing evaluation assumptions such as the existence of a single ground truth, deterministic outputs, and objective correctness.

Objective:
In this paper, we examine LLM evaluation as a general, task-dependent concept through the lens of SE tasks.

Methods:
We discuss why reliable evaluation is essential for trust, adoption, and meaningful assessment of LLM-based tools, summarize the current state of evaluation practices, including manual evaluation, benchmarks, automatic metrics, and emerging evaluation frameworks, and highlight their limitations in realistic AI4SE settings.

Results:
We then identify key challenges facing current approaches, such as hallucination detection, reproducibility, human judgment noise, and misalignment between evaluation metrics and developer needs.
              
Conclusion:
Finally, we outline future directions aimed at advancing LLM evaluation toward more robust, scalable, and trustworthy methodologies, with the goal of stimulating discussion on principled evaluation practices that can keep pace with the growing role of LLMs in SE.
</div>
</div>
</li>  
<br>

            
<li>
<div style="text-align: justify">
<a href="https://conf.researchr.org/details/ease-2026/ease-2026-industry-papers/4/Understanding-the-Limits-of-Automated-Evaluation-for-Code-Review-Bots-in-Practice">Understanding the Limits of Automated Evaluation for Code Review Bots in Practice</a>
<br><i>Veli Karakaya, Utku Boran Torun, Baykal Mehmet Uçar, Eray Tüzün</i>
<br> the International Conference on Evaluation and Assessment in Software Engineering (EASE 2026-Industry Track)
<br><button data-toggle="collapse" data-target="#demo82">See Abstract</button><br>

            <div id="demo82" class="collapse">
            Context:
Automated code review (ACR) bots are increasingly used in industrial software development to assist developers during pull request (PR) review. As adoption grows, a key challenge is how to evaluate the usefulness of bot-generated comments reliably and at scale. In practice, such evaluation often relies on developer actions and annotations that are shaped by contextual and organizational factors, complicating their use as objective ground truth.

Objective:
We examine the feasibility and limitations of automating the evaluation of LLM-powered ACR bots in an industrial setting. Rather than assuming strong alignment with human judgment, we investigate to what extent commonly used industrial datasets and evaluation setups support reliable automated evaluation.

Methods:
We analyze an industrial dataset from Beko comprising 2,604 bot-generated PR comments, each labeled by software engineers as useful. Two automated evaluation approaches, G-Eval and an LLM-as-a-Judge pipeline, are applied using both binary decisions and a 0–4 Likert-scale formulation, enabling a controlled comparison against developer-provided labels.

Results:
Across three LLM backends, Gemini-2.5-pro, GPT-4.1-mini, and GPT-5.2, both evaluation strategies achieve only moderate alignment with human labels. Agreement ratios range from approximately 0.44 to 0.62, with noticeable variation across models and between binary and Likert-scale formulations, indicating sensitivity to both model choice and evaluation design. Our findings highlight practical limitations in fully automating the evaluation of ACR bot comments in industrial contexts. Developer actions such as fixing or ignoring comments reflect not only comment quality, but also contextual constraints, prioritization decisions, and workflow dynamics that are difficult to capture through static artifacts.
              
Conclusion:
As a result, automated evaluation provides, at best, an approximate signal of usefulness and should be interpreted with caution when used for large-scale assessment of ACR systems.
</div>
</div>
</li>  
<br>

            
<li>
<div style="text-align: justify">
<a href="https://ieeexplore.ieee.org/document/11645111">PR-Aware Automated Unit Test Generation: Challenges and Opportunities</a>
<br><i>Vahid Haratian, Atakan Akar, Berk Çakar, Eray Tüzün</i>
<br> IEEE 50th Annual Computers, Software, and Applications Conference (COMPSAC 2026)
<br><button data-toggle="collapse" data-target="#demo81">See Abstract</button><br>

            <div id="demo81" class="collapse">
            Context:
Automated test generation has a substantial body of work, yet most studies focus on generating tests for complete software units (e.g., classes) and rely on metrics such as code coverage for assessment. In contrast, modern software development primarily evolves through small, targeted changes introduced in pull requests (PRs). Despite this, the crucial task of generating tests specifically for these PRs has been overlooked, and the performance of state-of-the-art tools for this purpose remains unknown.

Objective:
This study evaluates two distinct approaches for PR-aware test generation: EvoSuite, a leading search-based tool, and GPT-4o, one of the widely used large language models (LLM).

Methods:
To measure their effectiveness at validating PR-specific changes, we assess their ability to generate “fail-to-pass” (F2P) test cases-tests that fail on the code before the change and pass on the code after the change.

Results:
Our evaluation shows that EvoSuite outperformed GPT-4o, producing at least one F2P test for a significantly higher percentage of PRs (36% vs. 13%) The performance of GPT-4o was significantly hampered by a high rate of compilation errors (63%), whereas only 2% of EvoSuite's generated tests failed to run. Despite EvoSuite's relative success, our findings indicate that both tools are largely ineffective for this task, as they failed to generate any meaningful change-capturing tests for the large majority of the PRs (64%). Although in our evaluations, both generators could not achieve a high F2P ratio, and EvoSuite outperformed GPT-4o, we believe there are agentic code generation methods that hold a significant capacity.
              
Conclusion:
Ultimately, our work highlights a critical gap in tooling and calls for the development of high-performance test generators tailored to the incremental nature of modern software development.
</div>
</div>
</li>  
<br>

            
<li>
<div style="text-align: justify">
<a href="https://ieeexplore.ieee.org/document/11645236">Detecting Software Requirements Smells Through Domain-Augmented Generation</a>
<br><i>Orhun Aysan, Giray Akyol, Eray Tüzün</i>
<br> IEEE 50th Annual Computers, Software, and Applications Conference (COMPSAC 2026)
<br><button data-toggle="collapse" data-target="#demo80">See Abstract</button><br>

            <div id="demo80" class="collapse">
            Context:
The quality of software requirements is a critical determinant of success in mission-critical and large-scale software systems. Requirements smells, which indicate potential quality issues in software requirements, such as imprecision, ambiguity, and poor verifiability, can significantly impact project outcomes. Despite their crucial role in software projects, software requirement documents often contain inconsistencies, ambiguities, and conflicts that are challenging to detect and manage manually.

Objective:
We aim to develop a novel approach using data representation and a large language model (LLM) based approach to improve the detection of conflict and ambiguity requirements smells.

Methods:
We construct domain-specific vector databases from software requirements and domain knowledge documents, where vectors represent embedded requirements and contextual domain information. These databases are populated offline and utilized during inference time for semantic similarity-based retrieval and smell detection. We compare our domain-augmented generation based approach with traditional reasoning-based methods for performance evaluation using diverse retrievers. Additionally, we include zero-shot and one-shot prompt techniques.

Results:
Our experimental results demonstrate that our RAGbased approach detects requirements smells across multiple datasets using five LLMs: Claude 3.5 Sonnet, Claude 3.7 Sonnet, GPT-4o, o3-mini, and GPT-5. For conflict smell detection, compared to previous approaches on cross-datasets, these models have superior F1 scores, up from 0.566-0.804 to 0.676–0.857. The integration of domain knowledge showed mixed results, generally improving recall while decreasing precision and F1 scores. For ambiguity smell detection, the GPT-5 model achieved an F1 score of 0.783 compared to 0.762 of previous approaches. LLM-based approaches, besides GPT-4o, had better precision scores compared to previous approaches. Domain knowledge integration substantially increased the F1 score of the tested LLMs, with the most significant improvement observed in Claude 3.7 Sonnet, which rose from 0.526 to 0.677. In contrast, misleading or low-quality domain knowledge decreased F1 scores.
              
Conclusion:
The proposed RAG-based approach offers a promising automated solution for detecting requirements smells, demonstrating competitive performance compared to existing methods. Integrating domain knowledge enhances detection capabilities while highlighting the importance of balancing precision and recall.
</div>
</div>
</li>  
<br>

            
<li>
<div style="text-align: justify">
<a href="https://dl.acm.org/doi/10.1145/3803437.3807734">SERSEM: Selective Entropy-Weighted Scoring for Membership Inference in Code Language Models</a>
<br><i>Kıvanç Kuzey Dikici, Serdar Kara, Semih Çağlar, Eray Tüzün, Sinem Sav</i>
<br> The 34th ACM International Conference on the Foundations of Software Engineering (FSE 2026)
<br><button data-toggle="collapse" data-target="#demo79">See Abstract</button><br>

            <div id="demo79" class="collapse">
            Context:
As Large Language Models (LLMs) for code increasingly utilize massive, often non-permissively licensed datasets, evaluating data contamination through Membership Inference Attacks (MIAs) has become critical.

Objective:
We propose SERSEM (Selective Entropy-Weighted Scoring for Membership Inference), a novel white-box attack framework that suppresses uninformative syntactical boilerplate to amplify specific memorization signals.

Methods:
SERSEM utilizes a dual-signal methodology: first, a continuous character-level weight mask is derived through static Abstract Syntax Tree (AST) analysis, spellchecking-based multilingual logic detection, and offline linting. Second, these heuristic weights are used to pool internal transformer activations and calibrate token-level Z-scores from the output logits.

Results:
Evaluated on a 25,000-sample balanced dataset, SERSEM achieves a global AUC-ROC of 0.7913 on the StarCoder2-3B model and 0.7867 on the StarCoder2-7B model, consistently outperforming the implemented probability-based baselines Loss, Min-K% Prob, and PAC. 
              
Conclusion:
Our findings demonstrate that focusing on human-centric coding anomalies provides a significantly more robust indicator of verbatim memorization than sequence-level probability averages.
</div>
</div>
</li>  
<br>

          
<li>
<div style="text-align: justify">
<a href="https://link.springer.com/chapter/10.1007/978-3-032-36590-3_25">LLM Firewall: Private LLM Program Repair Using Hybrid Intent Inference</a>
<br><i>Giray Akyol, İlke Latifoğlu, Atakan Kaya, Eray Tüzün</i>
<br> Euromicro Conference on Software Engineering and Advanced Applications (SEAA 2026)
<br><button data-toggle="collapse" data-target="#demo78">See Abstract</button><br>

            <div id="demo78" class="collapse">
            Context:
Tools based on Large Language Models (LLMs) are rapidly transforming Software Engineering (SE). Despite their benefits, the prevalent cloud-hosted deployment of LLM tools for SE necessitates transmitting sensitive proprietary code, posing a substantial privacy risk.

Objective:
We propose an “LLM Firewall” as a novel system designed to reconcile these two points. 

Methods:
It works as an intermediate layer between the local environment and cloud LLMs using a mix of masking, obfuscation and intent inference. The system is adaptable by having eight configurations to suit different privacy and utility requirements. The firewall was evaluated on code repair tasks using a subset of the Defects4J dataset, consisting of six projects and 213 bug repair tasks, via three models: Gemini 2.5 Flash-Lite, Llama Scout and GPT-5.2.

Results:
The intent inference based approach shows a less than 3% drop (from 23.01% to 20.03%) in code repair performance on average across three models while having considerably less information leakage compared to sending the full context. The drop in information leakage is evidenced by more than a 45x drop in model confidence (from -0.0212 to -1.0153) in reconstruction attacks, combined with a 10% drop in relative reconstruction CodeBLEU similarity on average. We find that the intent inference based approach can fix more than three times the number of bugs of a locally hosted model while having little information leakage.
              
Conclusion:
The LLM Firewall offers a viable approach to mitigate data exposure concerns associated with cloud-based LLMs in SE. Our approach enables users to achieve a balance between privacy requirements and the performance benefits of scalable cloud infrastructures.
</div>
</div>
</li>  
<br>

           
<li>
<div style="text-align: justify">
<a href="https://dl.acm.org/doi/10.1145/3844135.3845865">ATIBA: Grounded Integrity and Quality Checking for Research Papers</a>
<br><i>Veli Karakaya, Semih Çağlar, Yusuf Yiğit Korkmaz, Eray Tüzün</i>
<br> The 1st International Workshop on Automated Techniques for Integrity and Quality in Software-Engineering Research (ATIQSER 2026 co-located with ASE 2026)
<br><button data-toggle="collapse" data-target="#demo77">See Abstract</button><br>

            <div id="demo77" class="collapse">
            Context:
Checking a manuscript's reference integrity, its compliance with a target venue's specific submission rules, and its adherence to community reporting standards is manual, repetitive, and different for every venue so in practice it is done inconsistently or skipped.

Objective:
We present ATIBA, a tool that runs five grounded integrity and quality checks on a manuscript: a reference-integrity check that verifies each citation against bibliographic sources and flags retracted or unfindable references; a venue/track compliance check that derives submission criteria directly from a venue's own call-for-papers page and evaluates the manuscript against them, each verdict anchored to a verbatim quote from that page; an empirical-standards compliance check against the ACM SIGSOFT Empirical Standards, with a hallucination defence that discards any evidence quote it cannot locate verbatim in the manuscript; a multi-mode AI review (venue-specific, formal, and page-anchored annotation) powered by GPT-5.4 through Azure OpenAI; and a citation-suggestion feature that proposes candidate references for a manuscript and verifies each against bibliographic sources before it is shown to the user.

Methods:
All five checks are designed around the same principle: an LLM is only trusted to judge, never to invent the evidence it judges against. We evaluated ATIBA through a moderated user study with 13 non-author participants.

Results:
Agreement across the six survey items ranged from 69% to 92%, with a mean of 85%, providing initial evidence of positive perceived usefulness across the evaluated workflows.
              
Conclusion:
These findings establish perceived usefulness; objective accuracy remains to be measured.
</div>
</div>
</li>  
<br>

      
<li>
<div style="text-align: justify">
<a href="https://www.researchgate.net/publication/403258864_Fixpad_Automated_Bug_Fix_Verification_Using_LLM_Agents">Fixpad++: Automated Bug Fix Verification Using LLM Agents</a>
<br><i>Mustafa Özkan İr, Mehmet Dedeler, Anil Koyuncu, Eray Tüzün</i>
<br> 3rd ACM/IEEE International Conference on AI-powered Software (AIware 2026)
<br><button data-toggle="collapse" data-target="#demo76">See Abstract</button><br>

            <div id="demo76" class="collapse">
            Context:
Verifying bug fixes before patches are released to end users is a critical step in the software development lifecycle. However, this process is often manual, repetitive, and error-prone, especially for crash bugs triggered through Graphical User Interface (GUI) interactions in desktop applications. Despite recent advancements in LLM-driven software agents, existing work primarily targets bug reproduction without addressing fix verification, while approaches that do focus on verification rely on source code access, making them inapplicable to closed-source GUI-based desktop applications.

Objective:
This paper introduces Fixpad++, a framework designed to automatically verify bug fixes in the Notepad++ desktop application using LLM-powered agents.

Methods:
Fixpad++ employs a two-phase approach: first, a multi-modal multi-agent system interacts with the buggy version to reproduce the reported crash using visual parsing and LLM reasoning. Second, upon successful reproduction, a trajectory replay mechanism executes the recorded action sequence on the patched version to validate the fix. We evaluated Fixpad++ on FixPad-Bench, a new dataset of 105 evaluation instances derived from 22 real-world Notepad++ crash bugs, including valid and invalid patches.

Results:
The system achieved a reproduction success rate of 72.73\% with an average time of 174.07 seconds. Among the successfully reproduced cases, Fixpad++ correctly verified valid fixes with 87.50\% accuracy and detected invalid fixes with 77.05\% accuracy, outperforming OpenAI’s Computer-Using Agent (CUA).
              
Conclusion:
Fixpad++ demonstrates the effectiveness of specialized LLM agent architectures for automated bug fix verification in GUI-based desktop applications, offering a practical solution for automating verification workflows without requiring access to source code.
</div>
</div>
</li>  
<br>

         
<li>
<div style="text-align: justify">
<a href="https://www.researchgate.net/publication/402806252_Automated_Classification_of_Human_Code_Review_Comments_with_Large_Language_Models">Automated Classification of Human Code Review Comments with Large Language Models</a>
<br><i>Semih Çağlar, Şükrü Eren Gökırmak, Eray Tüzün</i>
<br> The 30th edition of the International Conference on Evaluation and Assessment in Software Engineering (EASE 2026)
<br><button data-toggle="collapse" data-target="#demo75">See Abstract</button><br>

            <div id="demo75" class="collapse">
            Context:
Code reviews are essential for maintaining software quality , yet many human review comments suffer from issues such as redundancy, vagueness, or lack of constructiveness. These types of comments may slow down feedback and obscure important insights. Prior work on code review comments mostly explore the detection and categorization of useful comments, while fine-grained categorization of comment issues remains underexplored.

Objective:
This work aims to design and evaluate an automated system for classifying code review comments according to specific categories of issues.

Methods:
We introduced a nine-label taxonomy for code review comments, covering six review comment smells and three common useful intents, and manually labeled 448 comments from a publicly available dataset. We benchmarked zero-shot and one-shot single-label classification over each comment and its associated unified diff hunk, comparing GPT-5-mini, LLaMA-3.3, and DeepSeek-R1. We reported macro-F1 as the primary metric. 

Results:
Zero-shot performance was moderate under class imbalance (macro-F1 0.360 to 0.374). One-shot exemplar conditioning had model-dependent effects: GPT-5-mini and DeepSeek-R1 macro-F1 scores improved, however LLaMA-3.3 suffered a slight decrease. Exemplars most consistently helped intent-boundary labels, whereas classification of evidence-sensitive labels remain challenging.
              
Conclusion:
Our results indicate that comment-diff evidence is sufficient for some labels but limited for evidence-sensitive smells. Future work includes adding thread context, improving intent-preserving rewrites, and validating robustness across platforms.
</div>
</div>
</li>  
<br>

          
<li>
<div style="text-align: justify">
<a href="https://arxiv.org/abs/2512.00869">Staying or Leaving? How Job Satisfaction, Embeddedness and Antecedents Predict Turnover Intentions of Software Professionals</a>
<br><i>Miikka Kuutila, Paul Ralph, Huilian Sophie Qiu, Ronnie de Souza Santos, Morakot Choetkiertikul, Amin Milani Fard, Rana Alkadhi, Xavier Devroey, Gregorio Robles, Hideaki Hata, Sebastian Baltes, Hera Arif, Vladimir Kovalenko, Shalini Chakraborty, Eray Tuzun, Gianisa Adisaputri</i>
<br> The 48th International Conference on Software Engineering (ICSE 2026)
<br><button data-toggle="collapse" data-target="#demo74">See Abstract</button><br>

            <div id="demo74" class="collapse">
            Context:
Voluntary turnover is common in the software industry, increasing recruitment and onboarding costs and the risk of losing organizational and tacit knowledge.

Objective:
This study investigates how job satisfaction, work-life balance, job embeddedness, and their antecedents, including job quality, personality traits, attitudes toward technical and sociotechnical infrastructure, and perceptions of organizational justice, relate to software professionals' turnover intentions.

Methods:
We conducted a geographically diverse cross-sectional survey of software professionals (N = 224) and analyzed the data using partial least squares structural equation modeling (PLS-SEM). Our model includes both reflective and formative constructs and tests 15 hypotheses grounded in occupational psychology and software engineering literature.

Results:
Job satisfaction and embeddedness were significantly negatively associated with software professionals' turnover intentions, while work-life balance showed no direct effect. The strongest antecedents for job satisfaction were work-life balance and job quality, while organizational justice was the strongest predictor of job embeddedness. 
              
Conclusion:
The resulting PLS-SEM model has considerably higher explanatory power for key outcome variables than previous work conducted in the software development context, highlighting the importance of both psychological (e.g., job satisfaction, job embeddedness) and organizational (e.g., organizational justice, job quality) factors in understanding turnover intentions of software professionals. Our results imply that improving job satisfaction and job embeddedness is the key to retaining software professionals. In turn, enhancing job quality, supporting work-life balance, and ensuring high organizational justice can improve job satisfaction and embeddedness, indirectly reducing turnover intentions.
</div>
</div>
</li>  
<br>

     
<li>
<div style="text-align: justify">
<a href="https://www.researchgate.net/publication/398227064_The_Software_Infrastructure_Attitude_Scale_SIAS_A_Questionnaire_Instrument_for_Measuring_Professionals%27_Attitudes_Toward_Technical_and_Sociotechnical_Infrastructure">The Software Infrastructure Attitude Scale (SIAS): A Questionnaire Instrument for Measuring Professionals' Attitudes Toward Technical and Sociotechnical Infrastructure</a>
<br><i>Miikka Kuutila, Paul Ralph, Huilian Sophie Qiu, Ronnie de Souza Santos, Morakot Choetkiertikul, Amin Milani Fard, Rana Alkadhi, Xavier Devroey, Gregorio Robles, Hideaki Hata, Sebastian Baltes, Vladimir Kovalenko, Shalini Chakraborty, Eray Tuzun, Hera Arif, Gianisa Adisaputri, Kelly Garcés, Anielle SL Andrade, Eyram Amedzor, Bimpe Ayoola, Keisha Gaspard-Chickoree, Arazoo Hoseyni</i>
<br> The 48th International Conference on Software Engineering (ICSE 2026)
<br><button data-toggle="collapse" data-target="#demo73">See Abstract</button><br>

            <div id="demo73" class="collapse">
            Context:
Recent software engineering (SE) research has highlighted the need for sociotechnical research, implying a demand for customized psychometric scales.

Objective:
We define the concepts of technical and sociotechnical infrastructure in software engineering, and develop and validate a psychometric scale that measures attitudes toward them.  

Methods:
Grounded in theories of infrastructure, attitudes, and prior work on psychometric measurement, we defined the target constructs and generated scale items. The scale was administered to 225 software professionals and evaluated using a split sample. We conducted an exploratory factor analysis (EFA) on one half of the sample to uncover the underlying factor structure and performed a confirmatory factor analysis (CFA) on the other half to validate the structure. Further analyses with the whole sample assessed face, criterion-related, and discriminant validity. 

Results:
EFA supported a two-factor structure (technical and sociotechnical infrastructure), accounting for 65% of the total variance with strong loadings. CFA confirmed excellent model fit. Face and content validity were supported by the item content reflecting cognitive, affective, and behavioral components. Both subscales were correlated with job satisfaction, perceived autonomy, and feedback from the job itself, supporting convergent validity. Regression analysis supported criterion-related validity, while the Heterotrait-Monotrait ratio of correlations (HTMT), the Fornell-Larcker criterion, and model comparison all supported discriminant validity.
              
Conclusion:
The resulting scale is a valid instrument for measuring attitudes toward technical and sociotechnical infrastructure in software engineering research. Our work contributes to ongoing efforts to integrate psychological measurement rigor into empirical and behavioral software engineering research.
</div>
</div>
</li>  
<br>

           
<li>
<div style="text-align: justify">
<a href="https://link.springer.com/chapter/10.1007/978-3-031-89063-5_56">SmartDelta Methodology: Automated Quality Assurance and Optimization for Incremental System Engineering</a>
<br><i>Benedikt Dornauer, Michael Felderer, Mehrdad Saadatmand, Muhammad Abbas, Nicolas Bonnotte, Andreas Dreschinski, Eduard Paul Enoiu, Eray Tüzün, Baykal Mehmet Uçar, Ömercan Devran, Robin Gröpler</i>
<br> The 22nd International Conference on Information Technology-New Generations (ITNG 2025)
<br><button data-toggle="collapse" data-target="#demo72">See Abstract</button><br>

            <div id="demo72" class="collapse">
            Context:
Modern software systems undergo frequent updates, continuously evolving with new versions and variants to offer new features, improve functionality, and expand usability. Given the rapid pace of software evolution, organizations require effective tools and methods to mitigate the challenges associated with these changes, also called deltas. 

Objective:
To address these challenges, the international SmartDelta Project joined industry and academia to develop and test solutions for incremental development and quality assurance.
                    
Methods:
This paper provides insights into the SmartDelta project achievements and highlights one main contribution: the SmartDelta Methodology, a domain-unspecific concept for delta management in incremental software engineering. 

Results:
This methodology enables companies to identify gaps in their continuous engineering environment across six stages and helps to discover new tools in various technical areas. 
              
Conclusion:
Additionally, the paper presents seven selected tools at different stages of the methodology.
</div>
</div>
</li>  
<br>

          
<li>
<div style="text-align: justify">
<a href="https://arxiv.org/pdf/2603.25391">LACY: Simulating Expert Mentoring for Software Onboarding
with Code Tours</a>
<br><i>Zeynep Begüm Kara, Aytekin İsmail, Ece Ateş, İzgi Nur Tamcı, Zehra İyigün, Selin Şirin Aslangül, Ömercan Devran, Baykal Mehmet Uçar, Eray Tüzün</i>
<br> ACM International Conference on the Foundations of Software Engineering (FSE 2026-Industry Track)
<br><button data-toggle="collapse" data-target="#demo71">See Abstract</button><br>

            <div id="demo71" class="collapse">
            Context:
Every software organization faces the onboarding challenge: helping newcomers navigate complex codebases, compensate for insufficient documentation, and comprehend code they did not author. Expert walkthroughs are among the most effective forms of support, yet they are expensive, repetitive, and do not scale.

Objective:
We present Lacy, a hybrid human-AI onboarding system that captures expert mentoring in reusable code tours—to our knowledge, the first hybrid approach combining AI-generated content with expert curation in code tours.
                    
Methods:
Our design is grounded in requirements derived from 20+ meetings, surveys, and interviews across a year-long industry partnership with Beko. Supporting features include Voice-to-Tour capture, comprehension quizzes, podcasts, and a dashboard. We deployed Lacy on Beko’s production environment and conducted a controlled study on a legacy finance system (30K+ LOC).

Results:
Learners using expert-guided tours achieved 83% quiz scores versus 57% for AI-only tours, preferred tours over traditional self-study, and reported they would need fewer expert consultations. Experts found tour creation less burdensome than live walkthroughs. 
              
Conclusion:
Beko has since adopted Lacy for organizational onboarding, and we release our code and study instruments as a replication package.
</div>
</div>
</li>  
<br> 

           
<li>
<div style="text-align: justify">
<a href="https://www.researchgate.net/publication/402095101_ImproBR_Bug_Report_Improver_Using_LLMs">ImproBR: Bug Report Improver Using LLMs</a>
<br><i>Emre Furkan Akyol, Mehmet Dedeler, Eray Tüzün</i>
<br> 30th International Conference on Evaluation and Assessment in Software Engineering (EASE 2026)
<br><button data-toggle="collapse" data-target="#demo70">See Abstract</button><br>

            <div id="demo70" class="collapse">
            Context:
Bug tracking systems (BTS) play a crucial role in software maintenance , yet developers frequently struggle with low-quality user-submitted reports that omit essential details such as Steps to Reproduce (S2R), Observed Behavior (OB), and Expected Behavior (EB). These inadequate descriptions lead to non-reproducible bugs, delaying resolution and wasting developer effort.

Objective:
We propose an LLM-based pipeline that automatically detects and improves bug reports by addressing missing, incomplete, and ambiguous S2R, OB, and EB sections. By restructuring instructions and generating clear, reproducible steps, our primary goal is to refine raw bug reports into complete, consistent, and actionable documents for developers.
                    
Methods:
ImproBR employs a multi-stage methodology centered on detection and improvement. After preprocessing raw bug reports, a hybrid detector that combines fine-tuned DistilBERT, heuristic analysis, and LLM analyzer identifies missing or ambiguous S2R, OB, and EB sections. Guided by the detector's output, ImproBR then uses GPT-4o mini with section-specific few-shot prompts to generate improvements. To enhance reliability and relevance, a Retrieval-Augmented Generation (RAG) pipeline supplements the LLM with contextual information from a knowledge base.

Results:
We evaluate ImproBR on Mojira, the bug tracker for Minecraft, a large-scale domain of user-generated, often low-quality bug reports, with reports on average only 7.9% structurally complete, improved to an average of 96.4% complete, by generating missing S2R, OB, and EB sections. Our manual evaluation of 139 challenging, real-world bug reports confirmed this practical impact. ImproBR more than doubled the proportion of executable S2R, from 28.8% to 67.6% on average, and raised the number of reproducible bug reports from just 1 to 13. The average run-time of our improvement pipeline for a single bug report is 23.94 seconds, helping developers avoid wasting time. 
              
Conclusion:
These results show that ImproBR not only ensures structural completeness but also generates more semantically and procedurally accurate content for developers.
</div>
</div>
</li>  
<br> 

         
<li>
<div style="text-align: justify">
<a href="https://ieeexplore.ieee.org/abstract/document/11334455">The Future of Generative AI in Software Engineering: A Vision From Industry and Academia in the European Genius Project</a>
<br><i>Robin Gröpler, Steffen Klepke, Jack Johns, Andreas Dreschinski, Klaus Schmid, Benedikt Dornauer, Eray Tüzün, Joost Noppen, Mohammad Reza Mousavi, Yongjian Tang, Johannes Viehmann, Selin Şirin Aslangül, Beum Seuk Lee, Adam Ziolkowski, Eric Zie</i>
<br> 2nd IEEE/ACM International Conference on AI-powered Software (AIware 2025)
<br><button data-toggle="collapse" data-target="#demo69">See Abstract</button><br>

            <div id="demo69" class="collapse">
            Context:
Generative AI (GenAI) has recently emerged as a groundbreaking force in Software Engineering, capable of generating code, identifying bugs, recommending fixes, and supporting quality assurance. While its use in coding tasks shows considerable promise, applying GenAI across the entire Software Development Life Cycle (SDLC) has not yet been fully explored. Critical uncertainties in areas such as reliability, accountability, security, and data privacy demand deeper investigation and coordinated action. 

Objective:
The GENIUS project, comprising over 30 European industrial and academic partners, aims to address these challenges by advancing AI integration across all SDLC phases.
                    
Methods:
It focuses on GenAI's potential, the development of innovative tools, and emerging research challenges, actively shaping the future of software engineering. This vision paper presents a shared perspective on the future of GenAI-driven software engineering, grounded in cross-sector dialogue as well as experiences and findings within the GENIUS consortium.

Results:
The paper explores four central elements: (1) a structured overview of current challenges in GenAI adoption across the SDLC; (2) a forward-looking vision outlining key technological and methodological advances expected over the next five years; (3) anticipated shifts in the roles and required skill sets of software professionals; and (4) the contribution of GENIUS in realising this transformation through practical tools and industrial validation.  
              
Conclusion:
This paper focuses on aligning technical innovation with business relevance. It aims to inform both research agendas and industrial strategies, providing a foundation for reliable, scalable, and industry-ready GenAI solutions for software engineering teams.
</div>
</div>
</li>  
<br> 

            
<li>
<div style="text-align: justify">
<a href="https://www.researchgate.net/publication/390212488_BugCraft_End-to-End_Crash_Bug_Reproduction_Using_LLM_Agents_in_Minecraft">BugCraft: End-to-End Crash Bug Reproduction Using LLM Agents in Minecraft</a>
<br><i>Eray Yapağcı, Yavuz Alp Sencer Öztürk, Eray Tüzün</i>
<br> The 40th IEEE/ACM International Conference on Automated Software Engineering (ASE 2025)
<br><button data-toggle="collapse" data-target="#demo68">See Abstract</button><br>

            <div id="demo68" class="collapse">
            Context:
Reproducing game bugs, in our case crash bugs in continuously evolving games like Minecraft, is a notoriously manual, time-consuming, and challenging process to automate. Despite the success of LLM-driven bug reproduction in other software domains, games, with their complex interactive environments, remain largely unaddressed. 

Objective:
This paper introduces BugCraft, a novel end-to-end framework designed to automate the reproduction of crash bugs in Minecraft directly from user-submitted bug reports, addressing the critical gap in automated game bug reproduction. 
                    
Methods:
BugCraft employs a two-stage approach: first, a Step Synthesizer leverages LLMs and Minecraft Wiki knowledge to transform bug reports into high-quality, structured steps to reproduce (S2R). Second, an Action Model, powered by a vision-based LLM agent (GPT-4o) and a custom macro API, executes these S2R steps within Minecraft to trigger the reported crash. To facilitate evaluation, we introduce BugCraft-Bench, a curated dataset of Minecraft crash bug reports.

Results:
Evaluated on BugCraft-Bench, our framework successfully reproduced 30.23% of crash bugs end-to-end. The Step Synthesizer demonstrated a 66.28% accuracy in generating correct bug reproduction plans, highlighting its effectiveness in interpreting and structuring bug report information. 
              
Conclusion:
BugCraft demonstrates the feasibility of automated reproduction of crash bugs in complex game environments using LLMs, opening promising avenues for game testing and development. The framework and the BugCraft-Bench dataset pave the way for future research in automated game bug analysis and hold potential for generalization to other interactive game platforms. Finally, we make our code open at https://bugcraft2025.github.io/
</div>
</div>
</li>  
<br> 

           
<li>
<div style="text-align: justify">
<a href="https://dl.acm.org/doi/pdf/10.1145/3806655">Past, Present, and Future of Bug Tracking in the Generative AI Era</a>
<br><i>Utku Boran Torun, Mehmet Taha Demircan, Mahmut Furkan Gön, Eray Tüzün</i>
<br> ACM Transactions on Software Engineering and Methodology (TOSEM)
<br><button data-toggle="collapse" data-target="#demo67">See Abstract</button><br>

            <div id="demo67" class="collapse">
            Context:
Traditional bug tracking systems rely heavily on manual reporting, reproduction, classification, and resolution. These tasks are performed by various stakeholders, including end users, customer support, developers, and testers. This division of responsibilities requires significant coordination in addition to the considerable human time and effort. This reliance widens the communication gap between non-technical end users and developers, who are more technically inclined, slowing the process from bug discovery to resolution and deployment. Moreover, current solutions tend to be highly asynchronous; end users often wait hours, days, or even weeks before receiving an initial response, further delaying fixes and contributing to frustration.

Objective:
In this study, we examine the evolution of bug tracking practices, moving from early paper-based and manual reporting methods to today’s web-based platforms that dominate modern software development. Building on this trajectory, we outline our vision for the future: an AI-powered bug tracking framework that augments existing systems with intelligent, large language models (LLMs) and agent-driven automation, and we report on early adaptations of key components of this framework that provide initial empirical grounding for its feasibility.
                    
Methods:
Our approach tackles two main challenges: reducing the time to resolution and minimizing coordination overhead by bridging the gap between end-users and developers. In the proposed framework, end users report bugs in natural language. AI-driven agents refine these reports, attempt to reproduce them, and request any missing details. Bug reports are classified according to their severity, priority, and type. Valid and invalid bugs are automatically determined, and the invalid bug reports are either dismissed or resolved via no-code fixes suggested by agents. Valid bugs, once confirmed, are localized and assigned to developers, who review LLM-generated patches and verify their correctness. Verified patches are deployed using continuous integration and continuous development (CI/CD) pipelines.

Results:
This paper articulates our vision for an AI-powered bug tracking framework and examines the challenges and opportunities of integrating LLMs into bug tracking workflows. 
              
Conclusion:
We position the framework as a forward-looking design that can also augment today’s issue trackers, illustrating how automation can reduce turn around time while reshaping software maintenance into a more efficient, collaborative, and user-centric process.
</div>
</div>
</li>  
<br> 

            
<li>
<div style="text-align: justify">
<a href="https://www.researchgate.net/profile/Yahya-Elnouby/publication/395502922_DevScholar_A_Reuse Based_Approach_for_Evaluating_Developer_Contribution/links/68dd12d0d221a404b2a444f4/DevScholar-A-Reuse-Based-Approach-for-Evaluating-Developer-Contribution.pdf">DevScholar: A Reuse-Based Approach for Evaluating Developer Contribution</a>
<br><i>Yahya Elnouby, Selen Uysal, Umut Cihan, Hakan Erdogmus, Eray Tüzün</i>
<br> Euromicro Conference on Software Engineering and Advanced Applications
<br><button data-toggle="collapse" data-target="#demo66">See Abstract</button><br>

            <div id="demo66" class="collapse">
            Context:
Evaluating each developer’s contributions within collaborative software projects is essential for effective resource allocation, recognition of expertise, and identifying training needs. Traditional metrics such as lines of code (LOCs) or the number of commits fail to provide a comprehensive context since code varies in importance and complexity. On the other hand, writing reusable code is an essential coding practice that can serve as a metric for measuring the quality of the developers’ contributions.

Objective:
Our goal is to develop a methodology and a practical tool for evaluating developers’ reusable code contributions within a software project.
                    
Methods:
Drawing inspiration from Hirsch’s H-Index, a benchmark metric in academia, we constructed the Developer H-Index (DH-Index). It tracks each method’s usage throughout the project identified via call graphs akin to citations in academic research and links these references to the respective developer contributions. We also created a variation of the DH-Index that weighs method usage with the Lines-of-Code-Weighted Developer H-Index (LWDH-Index). We developed DevScholar, a publicly available prototype that extracts and analyzes method-based contributions from software developers of a Java project. We compared our tool’s capabilities with GitHub Insights on four Open Source Software (OSS) projects, Apollo, Spring Boot, Retrofit, and Dubbo but only presenting the results of Apollo project.

Results:
LWDH-Index resulted in a stronger metric, as it smoothed out the effect of the disproportionate contribution of frequently called methods that are too simple and of rarely called methods that are too long.
              
Conclusion:
In conclusion, compared to simple metrics based only on LOC or the number of commits, the DH-Index and LWDH-Index offer additional perspectives for evaluating developers’ contributions to reusable code within a software project team.
</div>
</div>
</li>  
<br> 

         
<li>
<div style="text-align: justify">
<a href="https://ieeexplore.ieee.org/document/11025643">RefExpo: Unveiling Software Project Structures through Advanced Dependency Graph Extraction</a>
<br><i>Vahid Haratian, Pouria Derakhshanfar, Vladimir Kovalenko, Eray Tüzün</i>
<br> IEEE/ACM 22nd International Conference on Mining Software Repositories (MSR 2025)
<br><button data-toggle="collapse" data-target="#demo65">See Abstract</button><br>

            <div id="demo65" class="collapse">
            Context:
The dependency graph (DG) of a software project offers valuable insights for identifying its key components and, hence has been leveraged in numerous studies. Nevertheless, there is a lack of reusable tools for DG extraction. Existing tools are either outdated and difficult to configure, or fail to provide accurate analysis. However, Integrated Development Environments (IDEs) are designed to address the above issues.

Objective:
This study introduces RefExpo2, a reusable DG extraction tool that supports multiple languages, such as Java, Python, and JavaScript.

                    
Methods:
RefExpo is a plugin based on IntelliJ which is a wellmaintained and reputed IDE. In addition, we compile an initial version of our dataset consisting of 20 Java and Python projects. We evaluated RefExpo’s validity at two levels: specific language features and comparisons against other existing tools, which we refer to as the micro and macro levels. 

Results:
Our evaluation shows RefExpo achieving 92% and 100% recall on micro test suites Judge and PyCG for Python and Java, respectively. In macrolevel experiments, RefExpo outperformed existing tools by at least 31 % and 7 % in finding unique and shared results (nonoverlapping and overlapping with other tools).
              
Conclusion:
The installable version of RefExpo is available on the IntelliJ marketplace3. Additionally, a short video describing its functionality is available on YouTube 1.1https://youtu.be/eCnPUlj6YgA
</div>
</div>
</li>  
<br> 

      
<li>
<div style="text-align: justify">
<a href="https://www.researchgate.net/profile/Ali-Isik 14/publication/389371831_Enhancing_Pull_Request_Reviews_Leveraging_Large_Language_Models_to_Detect_Inconsistencies_Between_Issues_and_Pull_Requests/links/67c0360696e7fb48b9d0b66c/Enhancing-Pull-Request-Reviews-Leveraging-Large-Language-Models-to-Detect-Inconsistencies-Between-Issues-and-Pull-Requests.pdf">Enhancing Pull Request Reviews: Leveraging Large Language Models to Detect Inconsistencies Between Issues and Pull Requests</a>
<br><i>Ali Tunahan Işık, Hatice Kübra Çağlar, Eray Tüzün</i>
<br> IEEE/ACM Second International Conference on AI Foundation Models and Software Engineering (Forge 2025)
<br><button data-toggle="collapse" data-target="#demo64">See Abstract</button><br>

            <div id="demo64" class="collapse">
            Context:
Efficient Pull Request (PR) review process is critical in software development. This process includes checking the alignment between PRs and their corresponding issues. The traditional manual PR review often struggles with identifying inconsistencies between the intended improvements or fixes outlined in issues and the actual changes proposed in PRs. This difference can lead to overlooked inconsistencies in the PR acceptance process.

Objective:
We aim to enhance the PR review process by leveraging modern LLMs to detect inconsistencies between issue descriptions and code changes in submitted PRs.

                    
Methods:
We manually labeled a statistically significant sample of PRs from the Transformers repository to assess their alignment with corresponding issue descriptions. Each PR was categorized into one of four groups: exact, missing, tangling, or missing and tangling. This labeled dataset served as the benchmark for evaluating the performance of four widely used models: Llama 3.1-70B-Instruct, Llama-3.1-405B-Instruct, GPT-4o, and GPT 4o mini. The models were tested using three distinct prompts designed to capture different aspects of issues and PRs. Each model was tasked with identifying tangled and missing elements, and their outputs were compared against the manually labeled data to assess their accuracy and reliability.

Results:
The manual labeling process in the stratified-sampled Transformers repository revealed the following distribution of PR-issue pair alignments: 68.04% were exact, 16.5% were missing, 13.40% were tangling, and 2.06% exhibited both missing and tangling characteristics. A strong correlation was observed between PR merge status and exact alignment, with 75.46% of merged PRs classified as exact, compared to only 29.03% of unmerged PRs. These findings highlight opportunities for improving the current code review process. For automated classification, the most effective prompt configuration combined issue text, PR text, and PR diff, enabling better detection of alignment inconsistencies. Among the models tested, GPT-4o and Llama-3.1-405B-Instruct delivered the highest performance, achieving the best F1 weighted scores of 0.5948 and 0.6190, respectively.
              
Conclusion:
Despite a notable correlation between PR merge status and exact alignment, our analysis revealed that merged PRs can still contain inconsistencies, such as missing or tangling changes. While the tested LLMs showed potential in automating PR-issue alignment, their current performance is limited. This underscores the need for further refinement to enhance their accuracy and reliability. Improved LLM-based tools could streamline the PR review process, reducing manual effort and enhancing code quality.
</div>
</div>
</li>  
<br> 

         
<li>
<div style="text-align: justify">
<a href="https://dl.acm.org/doi/abs/10.1145/3779119">Predicting the Next Generation of Key Developers: A Dual-Methodology Approach</a>
<br><i>Fereshteh Vedadi, Ali Emir Güzey, Giray Akyol, Eray Tüzün</i>
<br> ACM Transactions on Software Engineering and Methodology (TOSEM)
<br><button data-toggle="collapse" data-target="#demo63">See Abstract</button><br>

            <div id="demo63" class="collapse">
            Context:
In software projects, certain developers hold significant influence either by overseeing the entire project, focusing on specific components, or facilitating communication and coordination among teams. These key developers are vital in ensuring the project's overall success and ongoing maintenance. Given the significance of these individuals, proactively predicting them enables organizations to gain a competitive edge by nurturing their future talents. Numerous studies have focused on identifying a developer's current role in software projects across various contexts. However, there are limited investigations into forecasting a developer's future role within a project.

Objective:
Our research aims to address this gap by utilizing two distinct methodologies, each characterized by its unique set of features, to introduce an effective approach for predicting future key developers of a project based on developers’ initial activities.

                    
Methods:
Our first methodology leverages four established predictive models: k-Nearest Neighbors, Logistic Regression, Random Forest, and Naïve Bayes, trained on a set of features inspired by sports analytics. These features are analogous to those used to assess athletes’ performance in different kinds of sports and emphasize the evaluation of developers’ technical proficiency and collaborative dynamics within their first six months of contribution to software projects. The second methodology involves extracting young (inexperienced) and mature (experienced) developers using a neural embedding algorithm. Inspired by sports analytics, the aim is to connect the inexperienced and experienced statuses of developers. A multilayer perceptron (MLP) is trained on the historical embeddings of key developers. By applying diachronic alignment techniques, the current embedding space is mapped onto the past embedding space, allowing the trained MLP to use these aligned current embeddings to predict future developers.

Results:
We assessed our methodologies across four open-source projects: Vuejs-Core, Spring-Security, Moby, and Gitea. Based on the obtained results from the first methodology, Random Forest appears to be the most effective model among the four models evaluated in this study, achieving up to 72.29% F1 Score in predicting key developers based on their historical performance and collaboration metrics, utilizing two different sources of ground truth data. Meanwhile, the second methodology achieved up to 70.89% F1 Score with the AlignOP alignment technique in the same projects. While both methods are effective, results showed that combining the two methodologies can achieve up to 73.64% F1 Score, leveraging the strengths of both approaches.
              
Conclusion:
This combined approach not only enhances prediction accuracy but also provides a framework for organizations to proactively predict and cultivate future key developers, thereby contributing to the long-term success and sustainability of software projects.
</div>
</div>
</li>  
<br> 

           
<li>
<div style="text-align: justify">
<a href="https://www.researchgate.net/publication/396939770_Judge_the_Votes_A_System_to_Classify_Bug_Reports_and_Give_Suggestions">Judge the Votes: A System to Classify Bug Reports and Give Suggestions</a>
<br><i>Emre Dinç, Eray Tüzün</i>
<br> 2nd ACM International Conference on AI-powered Software (AIware 2025)
<br><button data-toggle="collapse" data-target="#demo62">See Abstract</button><br>

            <div id="demo62" class="collapse">
            Context:
A large number of bug reports are submitted in software projects on a daily basis, examined manually by practitioners to determine if code changes are needed (valid) or not (invalid). Invalid bug reports cause a great waste of resources, thus automated bug report classification is widely studied. However, there exists a gap using LLMs and prompting techniques for bug report classification.


Objective:
The aim of this study is to apply various LLM and ML methods to classify bug reports as valid or invalid, and to determine strengths and weaknesses of the LLMs for bug report classification. 

                    
Methods:
We trained machine learning models on the dataset, and established a retrieval augmented generation pipeline by indexing the training data to see how it affects LLM performance in classification. Lastly, we compared the performance of the majority vote of the three models we chose and compared it with the Judge LLM which is provided both with examples and models votes.

Results:
Fine-tuned transformers proved to be the most effective classifiers, with RoBERTa achieving the highest F1 score of 0.909. In contrast, zero-shot LLMs have shown a poor performance, with F1 scores ranging from 0.531 to 0.737. Although RAG-based few-shot prompting significantly boosted LLM performance, lifting the top score to 0.815, they still did not surpass the fine-tuned models. Finally, our Judge LLM pipeline yielded an F1 score of 0.871.
              
Conclusion:
Our evaluation confirms that fine-tuned semantic classifiers remain the most cost-effective and highest-accuracy solution for binary bug-report classification. Using RAG with LLMs substantially improves model performance, although the scores do not surpass our top fine-tuned models.
</div>
</div>
</li>  
<br> 

           
<li>
<div style="text-align: justify">
<a href="https://www.researchgate.net/publication/395359325_Automated_Inline_Comment_Smell_Detection_and_Repair_with_Large_Language_Models">Automated Inline Comment Smell Detection and Repair with Large Language Models</a>
<br><i>Hatice Kübra Çağlar, Semih Çağlar, Eray Tüzün</i>
<br> The 40th IEEE/ACM International Conference on Automated Software Engineering (ASE 2025)
<br><button data-toggle="collapse" data-target="#demo61">See Abstract</button><br>

            <div id="demo61" class="collapse">
            Context:
Code comments play a critical role in improving code readability, maintainability, and collaborative development. However, comments may deviate from best practices due to software evolution, where code changes are not reflected in comments, as well as practitioner-related issues such as vague descriptions, redundancy, or misaligned intent. These issues lead to various comment smells that degrade software quality. While prior studies have explored comment inconsistencies, most are limited in scope, either addressing a narrow subset of smells or focusing solely on detection without considering repair.


Objective:
This study evaluates the effectiveness of large language models (LLMs) in both detecting and repairing inline code comment smells, using a comprehensive taxonomy of code comment smell types.

                    
Methods:
We extended a prior data set by incorporating repaired versions of smelly comments, resulting in 2,211 unique instances. Four LLMs—GPT-4o-mini, o3-mini, DeepSeek-V3, and Codestral-2501—are evaluated under zero-shot and few-shot prompting strategies. To account for non-deterministic behavior in LLM outputs and ensure robustness, each configuration is executed five times. Detection performance is measured using accuracy, macro F1 score, and Matthews correlation coefficient (MCC); repair is evaluated using SBERT similarity, METEOR, and ROUGE-L. Our multi-stage pipeline feeds detection outputs into the repair phase, where the detection result with the highest macro F1 score is used to simulate the best possible repair scenario. Median scores across runs are reported for comparison.

Results:
o3-mini with few-shot prompting achieves the highest median detection performance: macro F1 of 0.41, MCC of 0.50, and accuracy of 0.72, exceeding the baseline of GPT-4. For repair, Codestral-2501 in the zero-shot setting yields the best results with a median SBERT score of 0.61, followed by DeepSeek-V3 and GPT-4o-mini at 0.53, and o3-mini at 0.46. Few-shot prompts improve detection, while zero-shot prompts are more effective for repair. 
              
Conclusion:
Lightweight LLMs such as o3-mini can achieve strong detection performance when guided by effective few-shot prompts. For example, o3-mini with few-shot prompting attains the highest median detection results: macro F1 of 0.41, MCC of 0.50, and accuracy of 0.72, surpassing the GPT-4 baseline. In contrast, repair tasks benefit more from zero-shot prompting, though they introduce challenges such as overfitting and the risk of generating new smells. Our findings support the development of practical tools, including a GitHub-integrated comment repair assistant, and motivate future work on dynamic prompt selection and multilingual benchmark construction.
</div>
</div>
</li>  
<br> 


<li>
<div style="text-align: justify">
<a href="https://www.researchgate.net/publication/395025445_Towards_Automated_Detection_of_Inline_Code_Comment_Smells">Towards Automated Detection of Inline Code Comment Smells</a>
<br><i>İpek Öztaş, Utku Boran Torun, Eray Tüzün</i>
<br> The International Conference on Evaluation and Assessment in Software Engineering (EASE 2025)
<br><button data-toggle="collapse" data-target="#demo60">See Abstract</button><br>

            <div id="demo60" class="collapse">
            Context:
Code comments are important in software development because they directly influence software maintainability and overall quality. Bad practices of code comments lead to code comment smells, negatively impacting software maintenance. Recent research has been conducted on classifying inline code comment smells, yet automatically detecting these still remains a challenge.


Objective:
We aim to automatically detect and classify inline code comment smells through machine learning (ML) models and a large language model (LLM) to determine how accurately each smell type can be detected. 

                    
Methods:
We enhanced a previously labeled dataset, where comments are labeled according to a determined taxonomy, by augmenting it with additional code segments and their associated comments. GPT-4, a large language model, was used to classify code comment smells on both the original and augmented datasets to evaluate its performance. In parallel, we trained and tested seven different machine learning algorithms on the augmented dataset to compare their classification performance against GPT-4.

Results:
The performance of models-particularly Random Forest, which achieved an overall accuracy of 69%, along with Gradient Boosting and Logistic Regression, each achieving 66% and 65%, respectively-establishes a solid baseline for future research in this domain. The Random Forest model outperformed all other ML models, by achieving the highest Matthew's Correlation Coefficient (MCC) score of 0.44. The augmented dataset improved the overall classification accuracy of the GPT-4 model's predictions from 34% to 55%.
              
Conclusion:
This study contributes to software maintainability by exploring the automatic detection and classification of inline code comment smells. We have made our augmented dataset and code ar-tifacts available online, offering a valuable resource for developing automated comment smell detection tools.
</div>
</div>
</li>  
<br> 


<li>
<div style="text-align: justify">
<a href="https://www.sciencedirect.com/science/article/pii/S0164121225002584?via%3Dihub">SAA: A framework for improving the software development process via 
visualization-based software analytics</a>
<br><i>Lara Merdol, Eray Tüzün, Ugur Dogrusoz</i>
<br> Journal of Systems and Software
<br><button data-toggle="collapse" data-target="#demo59">See Abstract</button><br>

            <div id="demo59" class="collapse">
            Context:
Software artifacts contain crucial information about a project. Analyzing these artifacts and their relationships yields valuable insights. During a software project’s lifecycle, software tracking tools are used to monitor artifacts. Mining metadata from modern software tracking tools provides extensive data for constructing comprehensive software artifact traceability graphs. These graphs aid decision-making in software development. While prior studies have used various software artifact graphs for analysis, comprehensive graphs are underexplored. Moreover, existing studies often lack interactive visualization for exploratory analysis.

Objective:
 A unified traceability graph with interactive visualization can illuminate a broader range of issues and enhance understanding through visual cues.
                    
Methods:
This article introduces the Software Artifact Analyzer (SAA) framework, leveraging artifact traceability graphs to support diverse analyses. A sample SAA tool demonstrates framework implementation, evaluated through quantitative and qualitative methods with focus groups and surveys.

Results:
Participants praised its potential to improve software processes but noted challenges in graph complexity management. Based on the surveys, the tool’s usability score was 74.5 out of 100, which is above average on the System Usability Scale (SUS), indicating its practicality. 
              
Conclusion:
The SAA framework offers broad applicability by enabling seamless implementation of new software analysis methods, providing project decision-makers with insightful visualizations of the analysis results.
</div>
</div>
</li>  
<br> 

       
<li>
<div style="text-align: justify">
<a href="https://link.springer.com/article/10.1007/s10664-025-10664-8">Process smells in practice: an evaluative case study</a>
<br><i> Uğur Can Altun, Ismail Sergen Göçmen, Emre Sülün, Erdem Tuna, Eray Tüzün</i>
<br> Empirical Software Engineering Journal
<br><button data-toggle="collapse" data-target="#demo59">See Abstract</button><br>

            <div id="demo59" class="collapse">
            Context:
Software development comprises many processes, including Code Review (CR) and Bug Tracking (BT). Although no perfect practices exist, recognizing bad practices helps avoid detrimental habits in CR and BT.

Objective:
This study investigates CR and BT process smells in industrial settings using Smellyzer, a detection tool based on established smell taxonomies. We aimed to explore the challenges, insights, and outcomes of applying a smell detection tool in real-world software projects. 
                    
Methods:
We conducted an evaluative case study involving a large-scale proprietary company, analyzing CR and BT smells in a large software project using Smellyzer. We collected data through pre-surveys, focus groups, questionnaires, follow-up study and tool-based analyses, and then analyzed these data using triangulation and grounded theory methods.

Results:
Practitioners confirmed the presence of CR and BT smells in their workflows and provided detailed feedback on root causes and their impacts on development efficiency. They also rated the tool’s usefulness at identifying CR smells as 5 out of 5 and BT smells as 4.6 out of 5. Its practicality, measured by the System Usability Scale, scored 77.5 for CR and 80.0 for BT smell detection.
              
Conclusion:
This study highlights the presence of CR and BT smells in industrial settings and their potential to affect workflow efficiency and software quality. While our tool, Smellyzer, proved effective in identifying these smells, the findings emphasize the importance of integrating theoretical frameworks with practical solutions. Future work should explore these smells across diverse project contexts and investigate their influence on development practices over time.
</div>
</div>
</li>  
<br> 

       
<li>
<div style="text-align: justify">
<a href="https://arxiv.org/abs/2412.18531">Automated Code Review In Practice</a>
<br><i> Umut Cihan, Vahid Haratian, Arda İçöz, Mert Kaan Gül, Ömercan Devran, Emircan Furkan Bayendur, Baykal Mehmet Uçar, Eray Tüzün</i>
<br> ICSE 2025 47th International Conference on Software Engineering
<br><button data-toggle="collapse" data-target="#demo58">See Abstract</button><br>

            <div id="demo58" class="collapse">
            Context:
Code review is a widespread practice among practitioners to improve software quality and transfer knowledge. It is often perceived as time-consuming due to the need for manual effort and potential delays in the development process. Several AI-assisted code review tools (Qodo, GitHub Copilot, Coderabbit, etc.) provide automated code reviews using large language models (LLMs). The overall effects of such tools in the industry setting are yet to be examined.

Objective:
This study examines the impact of LLM-based automated code review tools in an industry setting. 
                    
Methods:
The study was conducted within an industrial software development environment that adopted an AI-assisted code review tool (based on open-source Qodo PR Agent). 238 practitioners across ten projects had access to the tool. We focused our analysis on three projects, encompassing 4,335 pull
requests, of which 1,568 underwent automated reviews. Our data collection comprised three primary sources: (1) a quantitative
analysis of pull request data, including comment labels indicating whether developers acted on the automated comments, (2) surveys sent to developers regarding their experience with the reviews on individual pull requests, and (3) a broader survey of 22 practitioners capturing their general opinions on automated
code reviews.

Results:
73.8% of automated code review comments were labeled as resolved. However, the overall average pull request closure duration increased from five hours 52 minutes to eight hours 20 minutes, with varying trends observed across different projects. According to survey responses, most practitioners observed a minor improvement in code quality as a result of automated code reviews. 
              
Conclusion:
The LLM-based automated code review tool proved useful in software development, enhancing bug detection, increasing awareness of code quality, and promoting best practices. However, it also led to longer pull request closure times and introduced drawbacks such as faulty reviews, unnecessary corrections, and irrelevant comments. Based on these findings, we discussed how practitioners can more effectively utilize automated code review technologies.
</div>
</div>
</li>  
<br> 


<li>
<div style="text-align: justify">
<a>Uncovering the Challenges: A Study of Corner Cases in Bug-Inducing Commits</a>
<br><i> Atakan Şerifoğlu, Eray Tüzün</i>
<br>IEEE International Conference on Software Analysis, Evolution and Reengineering (SANER)
<br><button data-toggle="collapse" data-target="#demo57">See Abstract</button><br>

            <div id="demo57" class="collapse">
            Context:
In software development, accurately identifying bug-inducing commits (BICs) is crucial for maintaining code integrity and ensuring the reliability of software systems. The complexities involved in pinpointing the exact commits responsible for bugs necessitate a thorough investigation of the underlying issues and limitations of existing tools and algorithms.

Objective:
This study investigates and identifies corner cases in BIC identification, clarifying definitions and examining issues with existing algorithms and tools. By analyzing these cases, we aim to reveal challenges faced by current methods and propose insights for future improvements. 
                    
Methods:
We evaluated the SZZ algorithm and two large language models, GPT-4o and Llama 3.1, using a curated repository of corner case bugs with detailed reports. This setup allowed us to assess the strengths and weaknesses of both traditional algorithms and LLMs. 

Results:
The SZZ algorithm achieved a recall of 0.8 and a precision of 0.36, resulting in an F1 score of 0.5 for corner cases and a recall of 1 and a precision of 0.5 for non-corner cases with an F1 score of 0.67. In comparison, the LLMs showed varied performance: for corner cases, Llama had an MRR of 0.7, while GPT scored 0.5. For non-corner cases, both models performed better, with an MRR of 0.875. 
              
Conclusion:
Corner cases in BIC identification expose limitations in current methods, emphasizing the need for improved approaches to accurately handle these challenges.
</div>
</div>
</li>  
<br> 

         
<li>
<div style="text-align: justify">
<a href="https://scholar.google.com/scholar?hl=en&as_sdt=0%2C5&q=Evaluating+ReLink+for+Traceability+Link+Recovery+in+Practice&btnG=" >Evaluating ReLink for Traceability Link Recovery in Practice</a>
<br><i> Ayberk Yaşa, Cemhan Kaan Özaltan, Görkem Ayten, Fatih Kaplama, Ömercan Devran, Baykal Mehmet Uçar, Eray Tüzün</i>
<br>IEEE International Conference on Software Analysis, Evolution and Reengineering (SANER)
<br><button data-toggle="collapse" data-target="#demo56">See Abstract</button><br>

            <div id="demo56" class="collapse">
            Context:
Traceability is important in the software development life cycle for managing the connections among various software artifacts, particularly pull requests (PRs) and issues. Developers often neglect to link these manually, reducing traceability. Existing algorithms to recover these links have limited application in closed-source projects.

Objective:
In this study, we share the experience of using ReLink, a predictive PR-issue linking tool with visualization capabilities, in a closed-source project environment. 
                    
Methods:
ReLink stands out due to its availability as a fully functional web application and its semi-automated nature, which enhances usability. ReLink determines missing links between PRs and issues based on a confidence score normalized between 0 and 100, calculated using text similarity and heuristic rules.

Results:
The tool’s effectiveness was evaluated in both an open-source project and an industry-based case study. In the open-source project, ReLink achieved a top-5 accuracy of 0.80 and a precision of 0.77. In the industrial case study, ReLink’s effectiveness was validated by practitioners selecting the correct link from five issue suggestions, resulting in a top-5 accuracy of 0.86 and a mean reciprocal rank (MRR) of 0.84. 
              
Conclusion:
Through this experience, we offer insights into both the benefits and challenges of implementing traceability link recovery in the industry and provide recommendations for practitioners seeking to bridge traceability gaps efficiently. 
</div>
</div>
</li>  
<br> 

     
<li>
<div style="text-align: justify">
<a>Enhanced Code Reviews Using Pull Request Based Change Impact Analysis</a>
<br><i>İsmail Sergen Göçmen, Ahmed Salih Cezayir, Eray Tüzün</i>
<br>Empirical Software Engineering
<br><button data-toggle="collapse" data-target="#demo55">See Abstract</button><br>

            <div id="demo55" class="collapse">
            Context:
Code reviewing is an essential yet challenging activity due to the potential repercussions associated with changes to the codebase. While version control highlights differences between versions, it may not adequately alert developers to potential side effects of changes. Change impact analysis alongside code differences can guide reviewers in making informed decisions.

Objective:
We aim to enhance the code review process by providing helpful insights to reviewers by analyzing change impact.
                    
Methods:
We propose a novel change impact analysis approach with the granularity of pull requests by combining call graph-based dependency analysis and history mining techniques. By utilizing these, we calculate several file metrics and an overall risk score for each pull request. To validate the approach, we conducted two focus group sessions, including a feature feedback survey, a tool demo, a post-demo survey, and focus group discussions. Additionally, we performed experiments on three open-source projects to evaluate the computational feasibility.

Results:
From the focus groups, our approach received an average of 3.66 out of 5.0 for enhancing the code review experience across five aspects. The current risk score formula averaged 3.2 out of 5.0 for accurately representing change impact, with 71% agreement on the selected metrics. Experiments confirmed computational viability, with analysis times ranging from 7.4 to 22.43 seconds.
              
Conclusion:
Our study underscores the potential benefits of integrating change impact analysis into the code review process. By leveraging this approach, developers can conduct more thorough reviews, enhancing their ability to detect and mitigate potential issues arising from code changes.
</div>
</div>
</li>  
<br> 



<li>
<div style="text-align: justify">
<a href="https://doi.org/10.1002/smr.2750">A Serious Game Approach to Introduce the CodeReview Practice</a>
<br><i>Baris Ardic, Eray Tuzun</i>
<br>Journal of Software: Evolution and Process
<br><button data-toggle="collapse" data-target="#demo53">See Abstract</button><br>

            <div id="demo53" class="collapse">
            Context:
Code review is a widely utilized practice that focuses on improving code via manual inspections. However, this practice is not addressed adequately in a typical software engineering curriculum.

Objective:
We aim to help address the code review practice knowledge gap between the software engineering curricula and the industry with a serious game approach. We determine our learning objectives around the introduction of the code review process.
                    
Methods:
To realize these objectives, we design, build, and test the serious game. We then conduct three case studies with a total of 280 students. We evaluated the results by comparing the student's knowledge and confidence about code review before and after case studies, as well as evaluating how they performed in code review quizzes and game levels themselves. 

Results:
Our analysis indicates that students had a positive experience during gameplay, and an in-depth examination suggests that playing the game also enhanced their knowledge. We conclude that the game had a positive impact on introducing the code review process. 
              
Conclusion:
This study represents a step taken toward moving code review education from industry starting positions to higher education. The game and its auxiliary materials are available online.
</div>
</div>
</li>  
<br> 


            
<li>
<div style="text-align: justify">
<a href="https://doi.org/10.1109/ASE56229.2023.00015">Bus Factor Explorer</a>
<br><i>Egor Klimov, Muhammad Umair Ahmed, Nikolai Sviridov, Pouria Derakhshanfar, Eray Tuzun, Vladimir Kovalenko</i>
<br>38th IEEE/ACM International Conference on Automated Software Engineering (ASE)
<br><button data-toggle="collapse" data-target="#demo49">See Abstract</button><br>

            <div id="demo49" class="collapse">
            Context:
Bus factor (BF) is a metric that tracks knowledge distribution in a project. It is the minimal number of engineers that have to leave for a project to stall.

Objective:
Despite the fact that there are several algorithms for calculating the bus factor, only a few tools allow easy calculation of bus factor and convenient analysis of results for projects hosted on Git-based providers.
                    
Methods:
We introduce Bus Factor Explorer, a web application that provides an interface and an API to compute, export, and explore the Bus Factor metric via treemap visualization, simulation mode, and chart editor. It supports repositories hosted on GitHub and enables functionality to search repositories in the interface and process many repositories at the same time.

Results:
Our tool allows users to identify the files and subsystems at risk of stalling in the event of developer turnover by analyzing the VCS history.
              
Conclusion:
The application and its source code are publicly available on GitHub at https://github.com/JetBrains-Research/bus-factor-explorer. The demonstration video can be found on YouTube: https://youtu.be/uIoV79N14z8
</div>
</div>
</li>  
<br> 

            
<li>
<div style="text-align: justify">
<a href="https://link.springer.com/article/10.1007/s10664-023-10425-5">Taxonomy of inline code comment smells</a>
<br><i>Elgun Jabrayilzade, Ayda Yurtoglu, Eray Tuzun</i>
<br>Empirical Software Engineering An International Journal
<br><button data-toggle="collapse" data-target="#demo48">See Abstract</button><br>

            <div id="demo48" class="collapse">
            Context:
Code comments play a vital role in source code comprehension and software maintainability. It is common for developers to write comments to explain a code snippet, and commenting code is generally considered a good practice in software engineering. However, low-quality comments can have a detrimental effect on software quality or be ineffective for code understanding.
                        
Objective:
This study aims to create a taxonomy of inline code comment smells and determine how frequently each smell type occurs in software projects.
                        
Methods:
We conducted a multivocal literature review to define the initial taxonomy of inline comment smells. Afterward, we manually labeled 2447 inline comments from eight open-source projects where half of them were Java, and another half were Python projects. We created a taxonomy of 11 inline code comment smell types and found out that the smells exist in both Java and Python projects with varying degrees. 

Results:
Moreover, we conducted an online survey with 41 software practitioners to learn their opinions on these smells and their impact on code comprehension and software maintainability. The survey respondents generally agreed with the taxonomy; however, they reported that some smell types might have a positive effect on code comprehension in certain scenarios. We also opened pull requests and issues fixing the comment smells in the sampled projects, where we got a 27% acceptance rate.
              
Conclusion:
We share our manually labeled dataset online and provide implications for software engineering practitioners, researchers, and educators.

</div>
</div>
</li>  
<br> 


<li>
<div style="text-align: justify">
<a href="https://doi.org/10.1016/j.jss.2024.112101">Do code reviews lead to fewer code smells?</a>
<br><i>Erdem Tuna, Carolyn Seaman, Eray Tuzun</i>
<br>Journal of Systems and Software
<br><button data-toggle="collapse" data-target="#demo47">See Abstract</button><br>

            <div id="demo47" class="collapse">
            Context:
The code review process is conducted by software teams with various motivations. Among other goals, code reviews act as a gatekeeper for software quality.
                        
Objective:
In this study, we explore whether code reviews have an impact on one specific aspect of software quality, software maintainability. We further extend our investigation by analyzing whether code review process quality (as evidenced by the presence of code review process smells) influences software maintainability (as evidenced by the presence of code smells).
                        
Methods:
We investigate whether smells in the code review process are related to smells in the code that was reviewed by using correlation analysis. We augment our quantitative analysis with a focus group study to learn practitioners’ opinions.
              
Results:
Our investigations revealed that the level of code smells neither increases nor decreases in 8 out of 10 code reviews, regardless of the quality of the code review. Contrary to our own intuition and that of the practitioners in our focus groups, we found that code review process smells have little to no correlation with the level of code smells. We identified multiple potential reasons behind the counter-intuitive results based on our focus group data. Furthermore, practitioners still believe that code reviews are helpful in improving software maintainability.
              
Conclusion:
Our results imply that the community should update our goals for code review practices and reevaluate those practices to align them with more relevant and modern realities.

</div>
</div>
</li>  
<br> 

           
<li>
<div style="text-align: justify">
<a href="https://www.computer.org/csdl/proceedings-article/icsme/2024/956800a163/22NQCy7c8eI">Towards Unmasking LGTM Smells in Code Reviews: A Comparative Study of Comment-Free and Commented Reviews</a>
<br><i>Mahmut Furkan Gön, Burak Yetistiren, Eray Tuzun</i>
<br>40th International Conference on Software Maintenance and Evolution
<br><button data-toggle="collapse" data-target="#demo46">See Abstract</button><br>

            <div id="demo46" class="collapse">
            Context:
Code review is a crucial component of the software development life cycle and is adopted as a best practice in the industry. However, like any process, counterproductive practices and pitfalls exist within code review, such as the occurrence of the "Looks Good to Me" (LGTM) smell. LGTM smell occurs when superficial review is conducted. LGTM review smells potentially result in the accidental inclusion of low-quality changesets in the codebase, leading to severe bugs, possibly many reopens of the associated issues, and subsequent time wasted by additional changes to the changeset. 
                        
Objective:
In this study, we aim to explore LGTM smells and examine their potential impacts on the related repository.
                        
Methods:
Given the inherent challenge of automatically detecting LGTM smells in code reviews, this study introduces an alternative approach by categorizing code reviews into two distinct types: comment-free and commented reviews. The primary hypothesis is that comment-free reviews are more prone to LGTM smells due to their lack of detailed examination and discourse. To test this hypothesis, we conduct an empirical analysis on a subset of PRs comprising code reviews from five large-scale software projects. We further investigate the impact of comment-free and commented reviews on key development metrics, specifically focusing on the number of reopens and late commits in pull requests (PRs).
              
Results:
According to the results, 64.7% of the PRs in these projects exhibited comment-free reviews. Our manual analysis reveals that comment-free reviews exhibit the LGTM smell 3.5 times more frequently than the commented reviews. We also observed a statistically significant difference, indicating that comment-free review PRs tend to include more late commits (i.e., commits made after the reviewer’s approval) than the commented PRs. However, no statistically significant difference was observed in the reopening ratio of associated issues between comment-free reviews and commented reviews. 
              
Conclusion:
Our approach provides a novel method for detecting and exploring the impacts of LGTM smell, emphasizing the significance of comprehensive code reviews and setting the stage for future research aimed at automatically identifying LGTM smell occurrences.

</div>
</div>
</li>  
<br> 

            
<li>
<div style="text-align: justify">
<a href="https://dl.acm.org/doi/abs/10.1145/3617555.3617870">Do Developers Fix Continuous Integration Smells?</a>
<br><i>Ayberk Yaşa, Ege Ergül, Hakan Erdogmus, Eray Tuzun</i>
<br>PROMISE 2023: Proceedings of the 19th International Conference on Predictive Models and Data Analytics in Software Engineering
<br><button data-toggle="collapse" data-target="#demo45">See Abstract</button><br>

            <div id="demo45" class="collapse">
            Context:
Continuous Integration (CI) is a common software engineering practice in which the code changes are frequently merged into a software project repository after automated builds and tests have been successfully run. CI enables developers to quickly detect bugs, enhance the quality of the code, and shorten review times. However, developers may encounter some obstacles in following the CI principles. They may be unaware of them, they may follow the principles partially or they may even act against them. These behaviors result in CI smells. CI smells may in turn lessen the benefits of CI. Addressing CI smells rapidly allows software projects to fully reap the benefits of CI and increase its effectiveness.
                        
Objective:
The main objective of this study is to investigate how frequently developers address CI smells.
                        
Methods:
To achieve this objective, we first selected seven smells, then implemented scripts for detecting these smells automatically, and then ran the scripts in eight open-source software projects using GitHub Actions. To assess the resolution extent of CI smells by practitioners, we calculated the occurrences and time-to-resolution (TTR) of each smell.  
              
Results:
Our results suggest that Skipped Job smell has been fixed slightly more than other CI smells. The most frequently observed smell was Long Build, which was detected in an average of 19.03% of all CI builds. Fake Success smell does not get resolved in projects where it exists. 
              
Conclusion:
Our study reveals that practitioners do not fix CI smells in practice. Further studies are needed to explore the underlying reasons behind this, in order to recommend more effective strategies for addressing these smells.
</div>
</div>
</li>  
<br> 

         
<li>
<div style="text-align: justify">
<a href="https://dl.acm.org/doi/abs/10.1145/3643673">An Empirical Analysis of Issue Templates Usage in Large-Scale
Projects on GitHub</a>
<br><i>Emre Sülün, Metehan Saçakçı, Eray Tuzun</i>
<br>ACM Transactions on Software Engineering and Methodology
<br><button data-toggle="collapse" data-target="#demo44">See Abstract</button><br>

            <div id="demo44" class="collapse">
            Context:
GitHub Issues is a widely used issue tracking tool in open-source software projects. Originally designed with broad flexibility, its lack of standardization led to incomplete issue reports, impeding software development and maintenance efficiency. To counteract this, GitHub introduced issue templates in 2016, which rapidly became popular.
                        
Objective:
Our study assesses the current use and evolution of these templates in large-scale open-source projects and their impact on issue tracking metrics, including resolution time, number of reopens, and number of issue comments.
                        
Methods:
Employing a comprehensive analysis of 350 templates from 100 projects, we also evaluated over 1.9 million issues for template conformity and impact. Additionally, we solicited insights from open-source software maintainers through a survey.  
              
Results:
Our findings highlight issue templates’ extensive usage in 99 of the 100 surveyed projects, with a growing preference for YAML-based templates, a more structured template variant. Projects with a template exhibited markedly reduced resolution time (381.02 days to 103.18 days) and reduced issue comment count (4.95 to 4.32) compared to those without. The use of YAML-based templates further significantly decreased resolution time, the number of reopenings, and the discussion extent.
              
Conclusion:
Thus, our research underscores issue templates’ positive impact on large-scale open-source projects, offering recommendations for improved effectiveness.
</div>
</div>
</li>  
<br> 

        
<li>
<div style="text-align: justify">
<a href="https://dl.acm.org/doi/abs/10.1145/3611643.3613877">BFSig: Leveraging File Significance in Bus Factor Estimation</a>
<br><i>Vahid Haratian, Mikhail Evtikhiev, Pouria Derakhshanfar, Eray Tuzun, Vladimir Kovalenko</i>
<br>ESEC/FSE 2023: Proceedings of the 31st ACM Joint European Software Engineering Conference and Symposium on the Foundations of Software Engineering
<br><button data-toggle="collapse" data-target="#demo43">See Abstract</button><br>

            <div id="demo43" class="collapse">
            Context:
Software projects experience the departure of developers due to various reasons. As developers are one of the main sources of knowledge in software projects, their absence will inevitably result in a certain degree of knowledge depletion. Bus Factor (BF) is a metric to evaluate how this knowledge loss can affect the project’s continuity. Conventionally, BF is calculated as the smallest set of developers, removing over half the project knowledge upon departure.
                        
Objective:
Current state-of-the-art approaches measure developers’ knowledge by the number of authored files, utilizing version control system (VCS) information. However, numerous studies have shown that files in software projects have different significance. In this study, we explore how weighting files according to their significance affects the performance of two prevailing BF estimators.
                        
Methods:
We derive significance scores by computing five well-known graph metrics from the project’s dependency graph: PageRank, In- /Out-/All-Degree, and Betweenness Centralities. Furthermore, we introduce BFSig, a prototype of our approach. Finally, we present a new dataset comprising reported BF scores collected by surveying software practitioners from five prominent Github repositories. 
              
Results:
Our results indicate that BFSig outperforms the baselines by up to an 18% reduction in terms of Normalized Mean Absolute Error (NMAE). Moreover, BFSig yields 18% fewer False Negatives in identifying potential risks associated with low BF. Besides, our respondent confirmed BFSig versatility by showing its ability to assess the BF of the project’s subfolders.
              
Conclusion:
In conclusion, we believe to estimate BF from authorship, software components of higher importance should be assigned heavier weight. Currently, BFSig exclusively explores the topological characteristics of these components. Nevertheless, considering attributes such as code complexity and bug proneness could potentially enhance the performance of BFSig.
</div>
</div>
</li>  
<br> 

            
<li>
<div style="text-align: justify">
<a href="https://dl.acm.org/doi/abs/10.1145/3593434.3593504">Analyzing Bug Life Cycles to Derive Practical Insights</a>
<br><i>Çağrı Eren, Kerem Şahin, Eray Tuzun</i>
<br>27th International Conference on Evaluation and Assessment in Software Engineering (EASE 2023)
<br><button data-toggle="collapse" data-target="#demo42">See Abstract</button><br>

            <div id="demo42" class="collapse">
            Context:
Bug tracking systems define bug life cycles that outline their bug tracking process.
                        
Objective:
In this study, we assess bug life cycles to identify bottlenecks in the bug tracking processes, and examine the effectiveness of bug tracking system usage practices linked to bug states and state transitions.
                        
Methods:
To achieve this, we examined the bug life cycles of three open-source software projects which use Bugzilla as their bug tracking system. In total, we have analyzed 106.196 bugs gathered from these projects. We started by looking at the temporal and quantitative aspects of these projects’ bug life cycles. After that, we collected data about how bug life cycles differ over time. Finally, we inspected the frequency of reopened and state-looping bugs in these projects.
              
Results:
After our analysis, we have deduced that the presented temporal and quantitative analysis of bug life cycles is useful for finding bottlenecks and undesired behaviors in the bug tracking processes. We also inferred that examining the changes in bug life cycles over time can provide insights into how bug tracking practices changed throughout the project’s lifetime, and it can be used as a parameter to assess whether the bug tracking system usage has improved. Lastly, we deducted that analyzing undesired state trails’ frequency provides insights into the performance of bug tracking processes.
              
Conclusion:
 Based on the insights gained from analyzing bug life cycles with the presented methods, we believe that decision makers can improve their workflow by introducing or removing new states to the bug life cycle and adding new rules and restrictions to their bug tracking process.
</div>
</div>
</li>  
<br>           
                       
            
<li>
<div style="text-align: justify">
<a href="https://www.computer.org/csdl/proceedings-article/icssp/2023/119600a092/1OyNcT0ikQ8">Towards Better Code Reviews: Using Mutation Testing to Improve Reviewer Attention</a>
<br><i>Ziya Mukhtarov, Mannan Abdul, Mokhlaroyim Raupova, Javid Baghirov, Osama Tanveer, Haluk Altunel, Eray Tüzün</i>
<br> The International Conference on Software and System Processes (ICSSP 2023)
<br><button data-toggle="collapse" data-target="#demo41">See Abstract</button><br>

            <div id="demo41" class="collapse">
            Context:

Code reviews, while effective, can be crippled by process smells if not performed correctly. A typical process smell that harms the efficacy of code reviews is the ‘Looks Good To Me’ (LGTM) smell, wherein a reviewer approves a code review task without reviewing the code attentively. Low-quality code reviews can be harmful, as they can cause bugs to slip into a product codebase leading to potentially severe consequences.

Objective:
In this paper, we propose an innovative solution to potentially minimize the occurrence of the LGTM smell commonly found in code reviews.
                        
Methods:
We built a tool that is a proof-of-concept implementation of our solution, which incorporates the concept of mutation testing into code reviews. It provides a platform where pull request authors can apply mutations to the pull request code in GitHub.
              
Results:
Reviewer attention and review efficacy are measured based on their mutation score. We validated our proposed solution with eight developers and received promising results.
              
Conclusion:
To the best of our knowledge, our proof of concept implementation is the first-ever code review tool that uses the concept of mutation testing.

</div>
</div>
</li>  
<br>            
                     
            
            
<li>
<div style="text-align: justify">
<a href="https://dl.acm.org/doi/abs/10.1145/3558489.3559072">Assessing the quality of GitHub copilot’s code generation</a>
<br><i>Burak Yetistiren, Isik Ozsoy, Eray Tuzun</i>
<br> 18th International Conference on Predictive Models and Data Analytics in Software Engineering
<br><button data-toggle="collapse" data-target="#demo40">See Abstract</button><br>

            <div id="demo40" class="collapse">
            Context:

The introduction of GitHub’s new code generation tool, GitHub Copilot, seems to be the first well-established instance of an AI pair-programmer. GitHub Copilot has access to a large number of open-source projects, enabling it to utilize more extensive code in various programming languages than other code generation tools. Although the initial and informal assessments are promising, a systematic evaluation is needed to explore the limits and benefits of GitHub Copilot.

Objective:
The main objective of this study is to assess the quality of generated code provided by GitHub Copilot. We also aim to evaluate the impact of the quality and variety of input parameters fed to GitHub Copilot.

Methods:
To achieve this aim, we created an experimental setup for evaluating the generated code in terms of validity, correctness, and efficiency.
              
Results:
The results suggest that GitHub Copilot was able to generate valid code with a 91.5% success rate. In terms of code correctness, out of 164 problems, 47 (28.7%) were correctly, while 84 (51.2%) were partially correctly, and 33 (20.1%) were incorrectly generated.
              
Conclusion:
Our empirical analysis shows that GitHub Copilot is a promising tool based on the results we obtained, however further and more comprehensive assessment is needed in the future.

</div>
</div>
</li>  
<br>  
  
  
  
  <li>
<div style="text-align: justify">
<a href="https://doi.org/10.1016/j.infsof.2022.106956">Cleaning ground truth data in software task assignment</a>
<br><i>K. Ayberk Tecimer, Eray Tüzün, Cansu Moran, Hakan Erdogmus</i>
<br> Information and Software Technology Journal 2022
<br><button data-toggle="collapse" data-target="#demo39">See Abstract</button><br>

            <div id="demo39" class="collapse">
            Context:

In the context of collaborative software development, there are many application areas of task assignment such as assigning a developer to fix a bug, or assigning a code reviewer to a pull request. Most task assignment techniques in the literature build and evaluate their models based on datasets collected from real projects. The techniques invariably presume that these datasets reliably represent the “ground truth”. In a project dataset used to build an automated task assignment system, the recommended assignee for the task is usually assumed to be the best assignee for that task. However, in practice, the task assignee may not be the best possible task assignee, or even a sufficiently qualified one.

Objective:
We aim to clean up the ground truth by removing the samples that are potentially problematic or suspect with the assumption that removing such samples would reduce any systematic labeling bias in the dataset and lead to performance improvements.

Methods:
We devised a debiasing method to detect potentially problematic samples in task assignment datasets. We then evaluated the method’s impact on the performance of seven task assignment techniques by comparing the Mean Reciprocal Rank (MRR) scores before and after debiasing. We used two different task assignment applications for this purpose: Code Reviewer Recommendation (CRR) and Bug Assignment (BA).

Results:
In the CRR application, we achieved an average MRR improvement of 18.17% for the three learning-based techniques tested on two datasets. No significant improvements were observed for the two optimization-based techniques tested on the same datasets. In the BA application, we achieved a similar average MRR improvement of 18.40% for the two learning-based techniques tested on four different datasets.

Conclusion:
Debiasing the ground truth data by removing suspect samples can help improve the performance of learning-based techniques in software task assignment applications.

</div>
</div>
</li>
<br>
  
  
<li>
<div style="text-align: justify">
<a href="https://www.sciencedirect.com/science/article/pii/S0950584922001094">Taxonomy of bug tracking process smells: Perceptions of practitioners and an empirical analysis</a>
<br><i>Khushbakht Ali Qamar, Emre Sülün, Eray Tüzün</i>
<br> Information and Software Technology Journal 2022
<br><button data-toggle="collapse" data-target="#demo38">See Abstract</button><br>

            <div id="demo38" class="collapse">
            Context:

While there is no consensus on a formally specified bug tracking process, some certain rules and best practices for an optimal bug tracking process are accepted by many companies and open-source software (OSS) projects. Despite slight variations between different platforms, the primary aim of all these rules and practices is to perform a more efficient bug tracking process. Practitioners’ non-compliance with the best practices not only impedes the benefits of the bug tracking process but also negatively affects the other phases of software development life cycle.

Objective:
The goal of this study is to gain a better knowledge of the bad practices that occur during the bug tracking process (bug tracking process smells) and to perform quantitative analysis to show that these process smells exist in bug tracking systems. Moreover, we want to know the perception of software practitioners related to these process smells and also observe the impact of process smells on the bug tracking process.

Methods:
Based on the results of a multivocal literature review, we analyzed 60 sources in academic and gray literature and propose a taxonomy of 12 bad practices in the bug tracking process. To quantitatively analyze these process smells, we inspected bug reports collected from eight projects which use Jira, Bugzilla, and GitHub Issues. To get an idea about the perception of practitioners about the taxonomy of bug tracking process smells, we conducted a targeted survey with 30 software practitioners. Moreover, we statistically analyzed the impact of bug tracking process smells on the resolution time and reopening count of bugs.

Results:
We observed from our empirical results that a considerable amount of bug tracking process smells exist in all projects and some of the process smell categories have statistically significant impacts on quality and speed. Survey results shows that the majority of software practitioners agree with the proposed taxonomy of BT process smells.

Conclusion:
The statistical analysis reveals that bug tracking process smells have an impact on OSS projects. The proposed taxonomy may serve as a foundation for best practices and tool support for detecting and avoiding bug tracking process smells.

</div>
</div>
</li>
<br>
<li>
<div style="text-align: justify">
<a href="https://arxiv.org/abs/2204.07669">Investigating the Impact of Forgetting in Software Development</a>
<br><i>Utku Ünal, Eray Tüzün, Tamer Gezici, Ausaf Ahmed Farooqui</i>
<br>19th International Conference on Mining Software Repositories (MSR 2022)
<br><button data-toggle="collapse" data-target="#demo37">See Abstract</button><br>

            <div id="demo37" class="collapse">
            Context: Forgetting is defined as a gradual process of losing information. Even though there are many studies demonstrating the effect of forgetting in software development, to the best of our knowledge, no study explores the impact of forgetting in software development using a controlled experiment approach.

Objective: We would like to provide insights on the impact of forgetting in software development projects. We want to examine whether the recency & frequency of interaction impact forgetting in software development.
Methods: We will conduct an experiment that examines the impact of forgetting in software development. Participants will first do an initial task. According to their initial task performance, they will be assigned to either the experiment or the control group. The experiment group will then do two additional tasks to enhance their exposure to the code. Both groups will then do a final task to see if additional exposure to the code benefits the experiment group's performance in the final task. Finally, we will conduct a survey and a recall task with the same participants to collect data about their perceptions of forgetting and quantify their memory performance, respectively.

</div>
</div>
</li>
<br>
<li>
<div style="text-align: justify">
<a href="https://link.springer.com/article/10.1007/s10664-022-10129-2">Analyzing developer contributions using artifact traceability graphs</a>
<br><i>H. Alperen Cetin, Eray Tuzun</i>
<br>Empirical Software Engineering
<br><button data-toggle="collapse" data-target="#demo36">See Abstract</button><br>

            <div id="demo36" class="collapse">
            Context: In a software project, properly analyzing the contributions of developers could

provide valuable insights for decision-makers. The contributions of a developer could be
in many different forms such as committing and reviewing code, opening and resolving
issues. Previous approaches mainly consider the commit-based contributions which provide
an incomplete picture of developer contributions.
Objective: Different from the traditional commit-based approaches for analyzing developer
contributions, we aim to provide a more holistic approach to reflect the rich set of software
development activities using artifact traceability graphs.
Method: For analyzing the developer contributions, we propose a novel categorization of
developers (Jacks, Mavens and Connectors) in a software project. We introduce a set of algorithms on artifact traceability graphs to identify key developers, recommend replacements
for leaving developers and evaluate knowledge distribution among developers.
Results: We evaluate our proposed algorithms on six open-source projects and demonstrate
that the identified key developers match the top commenters up to 98%, recommended
replacements are correct up to 91% and identified knowledge distribution labels are
compatible 94% on average with the baseline approaches.
Conclusions: The proposed algorithms using artifact traceability graphs for analyzing developer contributions could be used by software project decision-makers in several scenarios.
(1) Identifying different types of key developers. (2) Finding a replacement developer in
large teams. (3) Evaluating the overall knowledge distribution amongst developers to take
early precautions.

</div>
</div>
</li>
<br>
<li>
<div style="text-align: justify">
<a href="https://onlinelibrary.wiley.com/doi/abs/10.1002/smr.2446">Characterizing duplicate bugs: Perceptions of practitioners and an empirical analysis</a>
<br><i>Berfin Kucuk,Idil Hanhan,Eray Tuzun</i>
<br>Journal of Software: Evolution and Process
<br><button data-toggle="collapse" data-target="#demo35">See Abstract</button><br>

            <div id="demo35" class="collapse">
            Bug handling is an essential part of the software development process. Ideally, in a bug-tracking system, bugs are reported, fixed, verified, and closed. In some cases, bugs have to be reopened mostly due to an incorrect fix. However, instead of reopening the existing bug report, users may submit a new report for a previously reported bug, which results in duplicate bug reports. Users might report duplicate bugs if they miss the previous bug report or if the previous bug is unresolved (i.e., in progress) and therefore cannot be reopened. These duplicate bug reports may cost extra maintenance efforts in triaging and bug fixing. There have been several studies on characterizing reopened bugs and duplicate bug reports; however, to the best of our knowledge, there has been no prior work on understanding the dynamics of their interaction, which is missed reopen bugs. Our study is based on analyzing the difference between duplicate and nonduplicate bugs and further categorizing the duplicate bugs. In this regard, we categorize duplicate bugs according to the original bug's resolution status at the duplicate's creation time as Master-Unresolved bugs and Master-Resolved (Missed Reopen) bugs to distinguish their properties. We compare these two types of bugs in terms of their relationship to their master bug, bug surface time, bug fix time, bug's severity, and the number of users involved. We perform case studies using the Eclipse and Mozilla projects' bug repositories that include more than 165,500 and 394,000 bug reports, respectively. Additionally, we investigate the perceived importance, impact, and causes of duplicate bugs, as well as the difference between nonduplicate and duplicate bugs and its categories for practitioners in the software industry by conducting a survey.
            </div>
        </div>
    </li>
    <br>
    <li>
        <div style="text-align: justify">
            <a href="https://arxiv.org/abs/2202.01523">Bus Factor In Practice</a>
            <br><i>Elgun Jabrayilzade, Mikhail Evtikhiev, Eray Tüzün, Vladimir Kovalenko</i>
            <br> 44th International Conference on Software Engineering (ICSE 2022)
            <br><button data-toggle="collapse" data-target="#demo34">See Abstract</button><br>

            <div id="demo34" class="collapse">
            Bus factor is a metric that identifies how resilient is the project to the sudden engineer turnover. It states the minimal number of engineers that have to be hit by a bus for a project to be stalled. Even though the metric is often discussed in the community, few studies consider its general relevance. Moreover, the existing tools for bus factor estimation focus solely on the data from version control systems, even though there exists other channels for knowledge generation and distribution. With a survey of 269 engineers, we find that the bus factor is perceived as an important problem in collective development, and determine the highest impact channels of knowledge generation and distribution in software development teams. We also propose a multimodal bus factor estimation algorithm that uses data on code reviews and meetings together with the VCS data. We test the algorithm on 13 projects developed at JetBrains and compared its results to the results of the state-of-the-art tool by Avelino et al. against the ground truth collected in a survey of the engineers working on these projects. Our algorithm is slightly better in terms of both predicting the bus factor as well as key developers compared to the results of Avelino et al. Finally, we use the interviews and the surveys to derive a set of best practices to address the bus factor issue and proposals for the possible bus factor assessment tool.
            </div>
        </div>
    </li>
    <br>
    <li>
        <div style="text-align: justify">
            <a href="https://ieeexplore.ieee.org/document/9610717">Towards a Taxonomy of Inline Code Comment Smells</a>
            <br><i>Elgun Jabrayilzade, Olcaytu Gürkan, Eray Tüzün</i>
            <br>IEEE 21st International Working Conference on Source Code Analysis and Manipulation (SCAM 2021)
            <br><button data-toggle="collapse" data-target="#demo33">See Abstract</button><br>

            <div id="demo33" class="collapse">
            Code comments play a vital role in source code comprehension and software maintainability. It is common for developers to write comments for explaining a code snippet. However, low-quality comments can have a detrimental effect on software quality or be ineffective for code understanding. This study aims to create a taxonomy of inline code comment smells and determine how commonly each smell type occurs in software projects. We conducted a multivocal literature review for defining the initial taxonomy of inline comment smells. Afterward, we manually labeled 899 inline comments from three open-source Java projects. We created a taxonomy of 11 inline code comment smell types and found out that the smells exist in practice with varying degrees.
            </div>
        </div>
    </li>
    <br>
    <li>
        <div style="text-align: justify">
            <a href="https://www.researchgate.net/publication/357871610_Bug_Tracking_Process_Smells_In_Practice">Bug Tracking Process Smells In Practice</a>
            <br><i>Erdem Tuna, Vladimir Kovalenko, Eray Tüzün</i>
            <br> 44th International Conference on Software Engineering (ICSE 2022)
            <br><button data-toggle="collapse" data-target="#demo32">See Abstract</button><br>

            <div id="demo32" class="collapse">
            Software teams use bug tracking (BT) tools to report and manage bugs. Each record in a bug tracking system (BTS) is a reporting entity consisting of several information fields. The contents of the reports are similar across different tracking tools, though not the same. The variation in the workflow of teams prevents defining an ideal process of running BTS. Nevertheless, there are best practices reported both in white and gray literature. Developer teams may not adopt the best practices in their BT process. This study investigates the non-compliance of developers with best practices, so-called smells, in the BT process. We mine bug reports of four projects in the BTS of JetBrains, a software company, to observe the prevalence of BT smells in an industrial setting. Also, we survey developers to see (1) if they recognize the smells,(2) their perception of the severity of the smells, and (3) the potential benefits of a BT process smell detection tool. We found that (1) smells occur, and their detection requires a solid understanding of the BT practices of the projects,(2) smell severity perception varies across smell types, and (3) developers considered that a smell detection tool would be useful for six of the smell categories.
            </div>
        </div>
    </li>
    <br>
    <li>
        <div style="text-align: justify">
            <a href="https://www.researchgate.net/publication/357745711_Teaching_Design_Patterns_Using_Interactive_Methods">Teaching Design Patterns Using Interactive Methods</a>
            <br><i>Ata Yurtsever, Eray Tüzün</i>
            <br> CSEE&T / HICSS 2022 ▪ Conference on Software Engineering Education and Training: Special Track of Hawaii International Conference on System Sciences
            <br><button data-toggle="collapse" data-target="#demo31">See Abstract</button><br>

            <div id="demo31" class="collapse">
            Even though design patterns are one of the most important building blocks in the current software engineering ecosystem, computer science and software engineering graduates face trouble applying these patterns. To address this, we propose a tutorial and an online lab assessment method to solidify the idea of design patterns for students. The tutorial part integrates a live coding session. The online lab assessment consists of a three-stage process (designing a solution using a class diagram, peer review, and implementation) where students are expected to come up with a fully working solution using design patterns. The proposed approach is applied twice over two semesters to a total sum of 196 students. We discuss the effects of these interactive educational methods on learning by comparing pre-surveys, post-surveys and analyzing final grades. The analysis of the surveys shows that live coding is highly beneficial in enhancing the understanding of design patterns.
            </div>
        </div>
    </li>
    <br>
    <li>
        <div style="text-align: justify">
            <a href="https://www.researchgate.net/profile/Elgun-Jabrayilzade/publication/357684242_An_Interactive_Approach_to_Teaching_Git_Version_Control_System/links/61da7f3ed4500608169b56aa/An-Interactive-Approach-to-Teaching-Git-Version-Control-System.pdf">An Interactive Approach to Teaching Git Version Control System</a>
            <br><i>Elgun Jabrayilzade, Fatih Sevban Uyanık, Emre Sülün, Eray Tüzün</i>
            <br> CSEE&T / HICSS 2022 ▪ Conference on Software Engineering Education and Training: Special Track of Hawaii International Conference on System Sciences
            <br><button data-toggle="collapse" data-target="#demo30">See Abstract</button><br>

            <div id="demo30" class="collapse">
            Although the Git version control system is widely used in software engineering, it has been observed that most Computer Science and Software Engineering students do not have the necessary knowledge and practices to use Git. To address this issue, we have prepared a Git and GitHub training program consisting of four sessions as a part of the Object-Oriented Software Engineering course where junior students utilized these tools for their term projects. The program was conducted in three academic terms for a total of 258 students. To evaluate the effectiveness of the training sessions, we have conducted two surveys, before (224 respondents) and after (200 respondents) the program. According to the survey results, the number of students considering themselves insufficient to use the tools for their projects decreased from 67% to 9% after the training program. Additionally, the majority of the students found the lectures and laboratory assignments beneficial
            </div>
        </div>
    </li>
    <br>
    <li>
        <div style="text-align: justify">
            <a href="https://www.sciencedirect.com/science/article/abs/pii/S0950584921001877">Towards a taxonomy of code review smells</a>
            <br><i>Emre Doğan, ErayTüzün</i>
            <br>Information and Software Technology
            <br><button data-toggle="collapse" data-target="#demo29">See Abstract</button><br>

            <div id="demo29" class="collapse">
            Code review is a crucial step of the software development life cycle in order to detect possible problems in source code before merging the changeset to the codebase. Although there is no consensus on a formally defined life cycle of the code review process, many companies and open source software (OSS) communities converge on common rules and best practices. In spite of minor differences in different platforms, the primary purpose of all these rules and practices leads to a faster and more effective code review process. Non-conformance of developers to this process does not only reduce the advantages of the code review but can also introduce waste in later stages of the software development.

Objectives:
The aim of this study is to provide an empirical understanding of the bad practices followed in the code review process, that are code review (CR) smells.

Methods:
We first conduct a multivocal literature review in order to gather code review bad practices discussed in white and gray literature. Then, we conduct a targeted survey with 32 experienced software practitioners and perform follow-up interviews in order to get their expert opinion. Based on this process, a taxonomy of code review smells is introduced. To quantitatively demonstrate the existence of these smells, we analyze 226,292 code reviews collected from eight OSS projects.

Results:
We observe that a considerable number of code review smells exist in all projects with varying degrees of ratios. The empirical results illustrate that 72.2% of the code reviews among eight projects are affected by at least one code review smell.

Conclusion:
The empirical analysis shows that the OSS projects are substantially affected by the code review smells. The provided taxonomy could provide a foundation for best practices and tool support to detect and avoid code review smells in practice.

</div>
</div>
</li>
<br>
<li>
<div style="text-align: justify">
<a href="https://ieeexplore.ieee.org/document/9604852">Augmenting Code Review Experience Through Visualization</a>
<br><i>Faruk Balcı, Dilruba Sultan Haliloğlu, Onur Şahin, Cankat Tilki, Mehmet Ata Yurtsever, Eray Tüzün</i>
<br>Working Conference on Software Visualization (VISSOFT 2021)
<br><button data-toggle="collapse" data-target="#demo28">See Abstract</button><br>

            <div id="demo28" class="collapse">
            Code review is a systematic inspection of the code-base. It ensures that the software satisfies the required functionalities and standards; thus, it is an essential stage in the modern development process and is used frequently in the industry. For a successful review, the reviewer should be able to identify defects; therefore, the process is highly dependent on the awareness of the reviewer. Currently, code review is done by comparing the line-by-line differences on the codebase. However, this does not give structural information, such as design pattern changes or dependency changes between services.To address this problem, we propose an augmented next-generation code review experience using visual and holistic approaches to streamline the reviewing process. The proposed code review experience shows the structural representation of the change by visualizing it into a UML-like relationship diagram. Along with this diagram, the risk percentage for each commit is highlighted to emphasize the differences that possibly can be most affected by the change. An artifact map is also produced that includes issue-commit relation for bug tracking, to make reviewers aware of the frequent issues that are brought up. This map also highlights the change frequency of the files, for focusing the reviewers on the possibly vulnerable parts of the software for better quality reviews. The proposed visualizations have been implemented in a plugin-based proof-of-concept tool integrated within GitHub, supporting the visual reviewing of changes in codebases developed with Java language.
            </div>
        </div>
    </li>
    <br>
    <li>
        <div style="text-align: justify">
            <a href="https://research.tue.nl/en/publications/a-fine-grained-data-set-and-analysis-of-tangling-in-bug-fixing-co">A Fine-grained Data Set and Analysis of Tangling in Bug Fixing Commits</a>
            <br><i>Steffen Herbold, Alexander Trautsch, Benjamin Ledel, Alireza Aghamohammadi, Taher Ahmed Ghaleb, Kuljit Kaur Chahal, Tim Bossenmaier, Bhaveet Nagaria, Philip Makedonski, Matin Nili Ahmadabadi, Kristóf Szabados, Helge Spieker, Matej Madeja, Nathaniel Hoy, Valentina Lenarduzzi, Shangwen Wang, Gema Rodriguez Perez, Ricardo Colomo-Palacios, Roberto Verdecchia, Paramvir Singh,Yihao Qin, Debasish Chakroborti, Willard Davis, Vijay Walunj, Hongjun Wu, Diego Marcilio, Omar Alam, Abdullah Aldaeej, Idan Amit, Burak Turhan, Simon Eismann, Anna-Katharina Wickert, Ivano Malavolta, Matúš Sulír, Fatemeh Fard, Austin Z Henley, Stratos Kourtzanidis, Eray Tüzün, Christoph Treude, Simin Maleki Shamasbi, Ivan Pashchenko, Marvin Wyrich, James C. Davis, Alexander Serebrenik, Ella Albrecht, Ethem Utku Aktas, Daniel Strüber, Johannes Erbel</i>
            <br>Empirical Software Engineering
            <br><button data-toggle="collapse" data-target="#demo27">See Abstract</button><br>

            <div id="demo27" class="collapse">
            Context: Tangled commits are changes to software that address multiple concerns at once. For researchers interested in bugs, tangled commits mean that they actually study not only bugs, but also other concerns irrelevant for the study of bugs.

Objective: We want to improve our understanding of the prevalence of tangling and the types of changes that are tangled within bug fixing commits.

Methods: We use a crowd sourcing approach for manual labeling to validate which changes contribute to bug fixes for each line in bug fixing commits. Each line is labeled by four participants. If at least three participants agree on the same label, we have consensus.

Results: We estimate that between 17% and 32% of all changes in bug fixing commits modify the source code to fix the underlying problem. However, when we only consider changes to the production code files this ratio increases to 66% to 87%. We find that about 11% of lines are hard to label leading to active disagreements between participants. Due to confirmed tangling and the uncertainty in our data, we estimate that 3% to 47% of data is noisy without manual untangling, depending on the use case.

Conclusion: Tangled commits have a high prevalence in bug fixes and can lead to a large amount of noise in the data. Prior research indicates that this noise may alter results. As researchers, we should be skeptics and assume that unvalidated data is likely very noisy, until proven otherwise.

</div>
</div>
</li>
<br>
<li>
<div style="text-align: justify">
<a href="https://ieeexplore.ieee.org/abstract/document/9496156/authors">What Makes Agile Software Development Agile</a>
<br><i>M. Kuhrmann,P Tell,R Hebig,J Ann-Christin Klunder,J Munch,O Linssen,D Pfahl,M Felderer,C Prause,S Macdonell,J Nakatumba-Nabende,D Raffo,S Beecham,E. Tuzun,G Lopez,N Paez,D Fontdevila,S Licorish,S Kupper,G Ruhe,E Knauss,O Ozcan-Top,P Clarke,F Hugh Mc Caffery,M Genero,A Vizcaino,M Piattini,M Kalinowski,T Conte,R Prikladnicki,S Krusche,A Coskuncay,E Scott,F Calefato,S Pimonova,R Pfeiffer,U Pagh Schultz,R Heldal,M Fazal-Baqaie,C Anslow,M Nayebi,K Schneider,S Sauer,D Winkler,S Biffl,C Bastarrica,I Richardson
</i>
<br>IEEE Transactions on Software Engineering
<br><button data-toggle="collapse" data-target="#demo26">See Abstract</button><br>

            <div id="demo26" class="collapse">
            Together with many success stories, promises such as the increase in production speed and the improvement in stakeholders' collaboration have contributed to making agile a transformation in the software industry in which many companies want to take part. However, driven either by a natural and expected evolution or by contextual factors that challenge the adoption of agile methods as prescribed by their creator(s), software processes in practice mutate into hybrids over time. Are these still agile In this article, we investigate the question: what makes a software development method agile We present an empirical study grounded in a large-scale international survey that aims to identify software development methods and practices that improve or tame agility. Based on 556 data points, we analyze the perceived degree of agility in the implementation of standard project disciplines and its relation to used development methods and practices. Our findings suggest that only a small number of participants operate their projects in a purely traditional or agile manner (under 15%). That said, most project disciplines and most practices show a clear trend towards increasing degrees of agility. Compared to the methods used to develop software, the selection of practices has a stronger effect on the degree of agility of a given discipline. Finally, there are no methods or practices that explicitly guarantee or prevent agility. We conclude that agility cannot be defined solely at the process level. Additional factors need to be taken into account when trying to implement or improve agility in a software company. Finally, we discuss the field of software process-related research in the light of our findings and present a roadmap for future research.
        </div>
    </div>
    </li>
    <br>
    <li>
        <div style="text-align: justify">
            <a href="https://ieeexplore.ieee.org/abstract/document/9491146">Ground Truth Deficiencies in Software Engineering: When Codifying the Past Can be Counterproductive</a>
            <br><i>E. Tüzün, H. Erdogmus, M. T. Baldassarre, M. Felderer, R. Feldt and B. Turhan</i>
            <br>IEEE Software
            <br><button data-toggle="collapse" data-target="#demo25">See Abstract</button><br>

            <div id="demo25" class="collapse">
            Many software engineering tools build and evaluate their models based on historical data to support development and process decisions. These models help us answer numerous interesting questions, but have their own caveats. In a real-life setting, the objective function of human decision-makers for a given task might be influenced by a whole host of factors that stem from their cognitive biases, subverting the ideal objective function required for an optimally functioning system. Relying on this data as ground truth may give rise to systems that end up automating software engineering decisions by mimicking past sub-optimal behaviour. We illustrate this phenomenon and suggest mitigation strategies to raise awareness.
            </div>
        </div>
    </li>
    <br>
    <li>
        <div style="text-align: justify">
            <a href="https://www.researchgate.net/publication/352106199_Detection_and_Elimination_of_Systematic_Labeling_Bias_in_Code_Reviewer_Recommendation_Systems">Detection and Elimination of Systematic Labeling Bias in Code Reviewer Recommendation Systems</a>
            <br><i>Kazım Ayberk Tecimer, Eray Tüzün, Eray Tüzün, Hamdi Dibeklioğlu, Hakan Erdogmus</i>
            <br>The International Conference on Evaluation and Assessment in Software Engineering (EASE 2021)
            <br><button data-toggle="collapse" data-target="#demo24">See Abstract</button><br>

            <div id="demo24" class="collapse">
            Reviewer selection in modern code review is crucial for effective code reviews. Several techniques exist for recommending reviewers appropriate for a given pull request (PR). Most code reviewer recommendation techniques in the literature build and evaluate their models based on datasets collected from real projects using open-source or industrial practices. The techniques invariably presume that these datasets reliably represent the "ground truth. " In the context of a classification problem, ground truth refers to the objectively correct labels of a class used to build models from a dataset or evaluate a model's performance. In a project dataset used to build a code reviewer recommendation system, the recommended code reviewer picked for a PR is usually assumed to be the best code reviewer for that PR. However, in practice, the recommended code reviewer may not be the best possible code reviewer, or even a qualified one. Recent code reviewer recommendation studies suggest that the datasets used tend to suffer from systematic labeling bias, making the ground truth unreliable. Therefore, models and recommendation systems built on such datasets may perform poorly in real practice. In this study, we introduce a novel approach to automatically detect and eliminate systematic labeling bias in code reviewer recommendation systems. The bias that we remove results from selecting reviewers that do not ensure a permanently successful fix for a bug-related PR. To demonstrate the effectiveness of our approach, we evaluated it on two open-source project datasets-HIVE and QT Creator-and with five code reviewer recommendation techniques-Profile-Based, RSTrace, Naive Bayes, k-NN, and Decision Tree. Our debiasing approach appears promising since it improved the Mean Reciprocal Rank (MRR) of the evaluated techniques up to 26% in the datasets used.
            </div>
        </div>
    </li>
    <br>
    <li>
        <div style="text-align: justify">
            <a href="https://ieeexplore.ieee.org/document/9582562">Towards a Taxonomy of Bug Tracking Process Smells: A Quantitative Analysis</a>
            <br><i>Khushbakht Ali Qamar, Emre Sülün, Eray Tüzün</i>
            <br>EuroMicro 2021
            <br><button data-toggle="collapse" data-target="#demo23">See Abstract</button><br>

            <div id="demo23" class="collapse">
            Code review is the process of inspecting code changes by a developer who is not involved in the development of the changeset. One of the initial and important steps of code review process is selecting code reviewer(s) for a given code change. To maximize the benefits of the code review process, the appropriate selection of the reviewer is essential. Code reviewer recommendation has been an active research area over the last few years, and many recommendation models have been proposed in the literature.
            <br>
            Bug tracking is the process of monitoring and
            reporting malfunctions or issues found in software. While there is
            no consensus on a formally specified bug tracking process, some
            certain rules and best practices for an optimal bug tracking
            process are accepted by many companies and open-source software
            (OSS) projects. Despite slight variations between different
            platforms, the primary aim of all these rules and practices is to
            perform a more efficient bug tracking process. Practitioners' noncompliance
            with the best practices not only impedes the benefits
            of the bug tracking process but also negatively affects the other
            phases of the life cycle of software development.
            In this study, based on the results of a multivocal literature
            review, we analyzed 60 sources in academic and gray literature
            and propose a taxonomy of 12 bad practices in the bug tracking
            process, that is bug tracking process smells. To quantitatively
            analyze these process smells, we inspect bug reports collected
            from six projects. Among these projects, four of them are Jirabased
            (MongoDB Core Server, Evergreen, Confluence Server &
            Data Center, Jira Server & Data Center) and the other two
            are Bugzilla-based (GCC and Wireshark). We observed that a
            considerable amount of bug tracking process smells exist in all
            projects with varying ratios.
        </div>
        </div>
    </li>
    <br>
    <li>
        <div style="text-align: justify">
            <a href="https://www.sciencedirect.com/science/article/abs/pii/S0167642321000459">A Review of Code Reviewer Recommendation Studies: Challenges and Future Directions</a>
            <br><i>H. Alperen Cetin, Emre Doğan, Eray Tüzün</i>
            <br>Science of Computer Programming Journal 2021
            <br><button data-toggle="collapse" data-target="#demo22">See Abstract</button><br>

            <div id="demo22" class="collapse">
            Code review is the process of inspecting code changes by a developer who is not involved in the development of the changeset. One of the initial and important steps of code review process is selecting code reviewer(s) for a given code change. To maximize the benefits of the code review process, the appropriate selection of the reviewer is essential. Code reviewer recommendation has been an active research area over the last few years, and many recommendation models have been proposed in the literature.
            <br>
            In this study, we conduct a systematic literature review by inspecting 29 primary studies published from 2009 to 2020. Based on the outcomes of our review: (1) most preferred approaches are heuristic approaches closely followed by machine learning approaches, (2) the majority of the studies use open source projects to evaluate their models, (3) the majority of the studies prefer incremental training set validation techniques, (4) most studies suffer from reproducibility problems, (5) model generalizability and dataset integrity are the most common validity threats for the models and (6) refining models and conducting additional experiments are the most common future work discussions in the studies.
        </div>
        </div>
    </li>
    <br>
     <li>
        <div style="text-align: justify">
            <a href="https://ieeexplore.ieee.org/document/9426000">Characterizing Duplicate Bugs: An Empirical Analysis</a>
            <br><i>Berfin Küçük, Eray Tüzün</i>
            <br>The Third International Workshop On Intelligent Bug Fixing, 2021
            <br><button data-toggle="collapse" data-target="#demo1">See Abstract</button><br>

            <div id="demo1" class="collapse">
            Bug  handling  is  an  essential  part  of  the  softwaredevelopment process. Ideally, in a bug tracking system, bugs arereported,  fixed,  verified,  and  closed.  In  some  cases,  bugs  haveto  be  reopened  mostly  due  to  an  incorrect  fix.  However,  insteadof  reopening  the  existing  bug  report,  users  may  submit  a  newreport on a previously reported bug, which causes duplicate bugreports.  Additionally,  users  might  report  duplicate  bugs  if  theyare unable to reopen the previously reported bugs due to the bugbeing unresolved (i.e., in progress) and when they miss previouslyreported bug reports. These duplicate bug reports may cost extramaintenance  efforts  in  triaging  and  fixing  bugs.There  have  been  several  studies  on  characterizing  reopenedbugs  and  duplicate  bug  reports,  however,  to  the  best  of  ourknowledge,  there  has  been  no  prior  work  on  understanding  thedynamics of their intersection, which ismissed reopenbugs. Ourstudy  is  based  on  analyzing  the  differences  between  duplicateand non-duplicate bugs, and further categorizing the duplicatedbugs.  In  this  regard,  we  categorize  duplicate  bugs  accordingto  their  creation  time  with  respect  to  their  master’s  resolutionstatus  as  Master-Unresolved  bugs  and  Master-Resolved  (MissedReopen  bugs)  to  distinguish  their  properties.  We  compare  thesetwo  different  types  of  bugs  in  terms  of  various  aspects  such  astheir  relationships  to  their  master  bugs,  bug  surface  time,  bugfix  time,  bug’s  severity,  and  the  number  of  users  involved.  Weperform case studies using the Eclipse and Mozilla projects’ bugrepositories  that  include  more  than  165,500  and  394,000  bugreports  respectively.

        </div>
        </div>
    </li>
        <br>

   <li>
        <div style="text-align: justify">
            <a href="https://www.sciencedirect.com/science/article/pii/S0950584920300021">RSTrace+: Reviewer Suggestion using Software Artifact Traceability Graphs</a>
            <br><i>Emre Sülün, Eray Tüzün, Uğur Doğrusöz</i>
            <br>Information and Software Technology, 2020
            <br><button data-toggle="collapse" data-target="#demo2">See Abstract</button><br>

            <div id="demo2" class="collapse">
            <br>Context:<br>
            Various types of artifacts (requirements, source code, test cases, documents, etc.) are produced throughout the lifecycle of a software. These artifacts are connected with each other via traceability links that are stored in modern application lifecycle management repositories. Throughout the lifecycle of a software, various types of changes can arise in any one of these artifacts. It is important to review such changes to minimize their potential negative impacts. To make sure the review is conducted properly, the reviewer(s) should be chosen appropriately.

            <br>Objective:<br>
            We previously introduced a novel approach, named RSTrace, to automatically recommend reviewers that are best suited based on their familiarity with a given artifact. In this study, we introduce an advanced version of RSTrace, named RSTrace+ that accounts for recency information of traceability links including practical tool support for GitHub.

            <br>Methods:<br>
            In this study, we conducted a series of experiments on finding the appropriate code reviewer(s) using RSTrace+ and provided a comparison with the other code reviewer recommendation approaches.

            <br>Results:<br>
            We had initially tested RSTrace+ on an open source project (Qt 3D Studio) and achieved a top-3 accuracy of 0.89 with an MRR (mean reciprocal ranking) of 0.81. In a further empirical evaluation of 40 open source projects, we compared RSTrace+ with Naive-Bayes, RevFinder and Profile based approach, and observed higher accuracies on the average.

            <br>Conclusion:<br>
            We confirmed that the proposed reviewer recommendation approach yields promising top-k and MRR scores on the average compared to the existing reviewer recommendation approaches. Unlike other code reviewer recommendation approaches, RSTrace+ is not limited to recommending reviewers for source code artifacts and can potentially be used for recommending reviewers for other types of artifacts. Our approach can also visualize the affected artifacts and help the developer to make assessments of the potential impacts of change to the reviewed artifact.
        </div>
        </div>
    </li>
    <br>
    <li>
        <div style="text-align: justify">
            <a href="https://dl.acm.org/doi/10.1145/3368089.3417932">CRSG: A Serious Game for Teaching Code Review</a>
            <br><i>Kaan Ünlü, Barış Ardıç, Eray Tüzün</i>
            <br>ESEC/FSE 2020 Tool Demonstrations Track, 2020
            <br><button data-toggle="collapse" data-target="#demo3">See Abstract</button><br>

            <div id="demo3" class="collapse">
            The application of code review in a development environment is essential, but this skill is not taught very often in an educational context despite its wide usage. To streamline the teaching process of code review, we propose a browser based "Code Review Serious Game" (CRSG) with high accessibility, progressive level difficulty and an evolvable foundation for prospective improvements or changes. The application is built as a serious game to reinforce the learning experience of its users by immersing them in its story and theme, helping them learn while having fun. The effectiveness of the game components are measured with a case study of 132 students of 2 software engineering courses. The promising result of this case study suggests CRSG can indeed be used effectively to teach code review. The demo video for the game can be accessed at https://youtu.be/FLnr3p4bhOg, and CRSG itself at: https://github.com/barisardic/crsg.
        </div>
        </div>
    </li>
    <br>
    <li>
        <div style="text-align: justify">
            <a href="https://www.researchgate.net/publication/343712903_Identifying_Key_Developers_using_Artifact_Traceability_Graphs"> Identifying Key Developers using Artifact Traceability Graphs</a>
            <br><i>H.Alperen Çetin, Eray Tüzün</i>
            <br>16th International Conference on Predictive Modeling in Software Engineering (PROMISE 2020)
            <br><button data-toggle="collapse" data-target="#demo4">See Abstract</button><br>

            <div id="demo4" class="collapse">
            Developers are the most important resource to build and maintain software projects. Due to various reasons, some developers take more responsibility, and this type of developers are more valuable and indispensable for the project. Without them, the success of the project would be at risk. We use the term key developers for these essential and valuable developers, and identifying them is a crucial task for managerial decisions such as risk assessment for potential developer resignations. We study key developers under three categories: jacks, mavens and connectors. A typical jack (of all trades) has a broad knowledge of the project, they are familiar with different parts of the source code, whereas mavens represent the developers who are the sole experts in specific parts of the projects. Connectors are the developers who involve different groups of developers or teams. They are like bridges between teams.

            To identify key developers in a software project, we propose to use traceable links among software artifacts such as the links between change sets and files. First, we build an artifact traceability graph, then we define various metrics to find key developers. We conduct experiments on three open source projects: Hadoop, Hive and Pig. To validate our approach, we use developer comments in issue tracking systems and demonstrate that the identified key developers by our approach match the top commenters up to 92%.
        </div>
        </div>
    </li>
    <br>
    <li>
        <div style="text-align: justify">
            <a href="https://ieeexplore.ieee.org/document/9206173">Creation of a Serious Game For Teaching Code Review: An Experience Report</a>
            <br><i>Barış Ardıç, İrem Yurdakul, Eray Tüzün</i>
            <br>32nd IEEE International Conference on Software Engineering Education & Training (CSEE&T 2020)
            <br><button data-toggle="collapse" data-target="#demo5">See Abstract</button><br>

            <div id="demo5" class="collapse">
            Code review, a manual inspection of source code by developers other than the author, is a frequently used practice for improving code quality in the software development life-cycle. Employing a tool-based review of code changes has become the norm for a wide variety of open source and industrial systems. Despite its widespread usage and importance, software development practices such as code review are often not addressed in typical Software Engineering education. To address this knowledge gap, we propose to use a serious game approach for teaching code review practices. In this study, we define our learning objectives and design a code review serious game along with its companion quizzes. Then we conduct a small preliminary experiment in order to procure feedback. Using the results of the experiment and participant interviews, we improve our game prototype for integration into a software engineering course while optimizing the initial experiment for student's benefit. We document the process, lessons learned and the future directions of the game. The results we gather indicate that the game is ready to be used in a software engineering course setting.
        </div>
        </div>
    </li>
    <br>
    <li>
        <div style="text-align: justify">
            <a href="https://dl.acm.org/doi/abs/10.1145/3360497">Understanding the knowledge gaps of software engineers: An empirical analysis based on SWEBOK </a>
            <br><i>Vahid Garouisi,  Görkem Giray, Eray Tüzün</i>
            <br>ACM Transactions on Computing Education, 2019
            <br><button data-toggle="collapse" data-target="#demo6">See Abstract</button><br>

            <div id="demo6" class="collapse">
            <br>Context:<br>
            Knowledge level and productivity of the software engineering (SE) workforce are the subject of regular discussions among practitioners, educators, and researchers. There have been many efforts to measure and improve the knowledge gap between SE education and industrial needs.

            <br>Objective:<br>
            Although the existing efforts for aligning SE education and industrial needs have provided valuable insights, there is a need for analyzing the SE topics in a more “fine-grained” manner; i.e., knowing that SE university graduates should know more about requirements engineering is important, but it is more valuable to know the exact topics of requirements engineering that are most important in the industry.

            <br>Method:<br>
            We achieve the above objective by assessing the knowledge gaps of software engineers by designing and executing an opinion survey on levels of knowledge learned in universities versus skills needed in industry. We designed the survey by using the SE knowledge areas (KAs) from the latest version of the Software Engineering Body of Knowledge (SWEBOK v3), which classifies the SE knowledge into 12 KAs, which are themselves broken down into 67 subareas (sub-KAs) in total. Our analysis is based on (opinion) data gathered from 129 practitioners, who are mostly based in Turkey.

            <br>Results:<br>
            Based on our findings, we recommend that educators should include more materials on software maintenance, software configuration management, and testing in their SE curriculum. Based on the literature as well as the current trends in industry, we provide actionable suggestions to improve SE curriculum to decrease the knowledge gap.
        </div>
        </div>
    </li>
    <br>
    <li>
        <div style="text-align: justify">
            <a href="https://ieeexplore.ieee.org/document/8870190">Investigating the Validity of Ground Truth in Code Reviewer Recommendation Studies </a> (Best Emerging Results and Vision Paper Award)
            <br><i>Emre Doğan,  Eray Tüzün,  K. Ayberk Tecimer  and  H. Altay Güvenir</i>
            <br>13th ACM/IEEE International Symposium on Empirical Software Engineering and Measurement (ESEM 2019)
            <br><button data-toggle="collapse" data-target="#demo7">See Abstract</button><br>

            <div id="demo7" class="collapse">
            Background: Selecting the ideal code reviewer in modern code review is a crucial first step to perform effective code reviews. There are several algorithms proposed in the literature for recommending the ideal code reviewer for a given pull request. The success of these code reviewer recommendation algorithms is measured by comparing the recommended reviewers with the ground truth that is the assigned reviewers selected in real life. However, in practice, the assigned reviewer may not be the ideal reviewer for a given pull request.Aims: In this study, we investigate the validity of ground truth data in code reviewer recommendation studies.Method: By conducting an informal literature review, we compared the reviewer selection heuristics in real life and the algorithms used in recommendation models. We further support our claims by using empirical data from code reviewer recommendation studies.Results: By literature review, and accompanying empirical data, we show that ground truth data used in code reviewer recommendation studies is potentially problematic. This reduces the validity of the code reviewer datasets and the reviewer recommendation studies. Conclusion: We demonstrated the cases where the ground truth in code reviewer recommendation studies are invalid and discussed the potential solutions to address this issue.
        </div>
        </div>
    </li>
    <br>
    <li>
        <div style="text-align: justify">
            <a href="https://dl.acm.org/doi/10.1145/3345629.3345637">Reviewer Recommendation Using Software Artifact Traceability Graphs </a>
            <br><i>Emre Sülün, Eray Tüzün, Uğur Doğrusöz</i>
            <br>15th International Conference on Predictive Models and Data Analytics in Software Engineering - PROMISE '19, 2019
            <br><button data-toggle="collapse" data-target="#demo8">See Abstract</button><br>

            <div id="demo8" class="collapse">
            Various types of artifacts (requirements, source code, test cases, documents, etc.) are produced throughout the lifecycle of a software. These artifacts are often related with each other via traceability links that are stored in modern application lifecycle management repositories. Throughout the lifecycle of a software, various types of changes can arise in any one of these artifacts. It is important to review such changes to minimize their potential negative impacts. To maximize benefits of the review process, the reviewer(s) should be chosen appropriately.

            In this study, we reformulate the reviewer suggestion problem using software artifact traceability graphs. We introduce a novel approach, named RSTrace, to automatically recommend reviewers that are best suited based on their familiarity with a given artifact. The proposed approach, in theory, could be applied to all types of artifacts. For the purpose of this study, we focused on the source code artifact and conducted an experiment on finding the appropriate code reviewer(s). We initially tested RSTrace on an open source project and achieved top-3 recall of 0.85 with an MRR (mean reciprocal ranking) of 0.73. In a further empirical evaluation of 37 open source projects, we confirmed that the proposed reviewer recommendation approach yields promising top-k and MRR scores on the average compared to the existing reviewer recommendation approaches.
        </div>
        </div>
    </li>
    <br>
    <li>
        <div style="text-align: justify">
            <a href="https://dl.acm.org/citation.cfm?id=3342487">
                Identifying the Most Valuable Developers Using Artifact Traceability Graphs</a>
            <br><i>H. Alperen Cetin</i>
            <br>In Proceedings of The 27th ACM Joint European Software Engineering Conference and Symposium on the
            Foundations of Software Engineering (ESEC/FSE 2019)
            <br><button data-toggle="collapse" data-target="#demo9">See Abstract</button><br>

            <div id="demo9" class="collapse">
            Finding the most valuable and indispensable developers is a crucial task in software development. We categorize these valuable developers into two categories: connector and maven. A typical connector represents a developer who connects different groups of developers in a large-scale project. Mavens represent the developers who are the sole experts in specific modules of the project.

To identify the connectors and mavens, we propose an approach using graph centrality metrics and connections of traceability graphs. We conducted a preliminary study on this approach by using two open source projects: QT 3D Studio and Android. Initial results show that the approach leads to identify the essential developers.

</div>
</div>
</li>
<br>
<li>
<div style="text-align: justify">
<a href="https://dl.acm.org/doi/10.1145/3338906.3342507">
Suggesting Reviewers of Software Artifacts Using Traceability Graphs</a>
<br><i>Emre Sülün</i>
<br>In Proceedings of The 27th ACM Joint European Software Engineering Conference and Symposium on the
Foundations of Software Engineering (ESEC/FSE 2019)
<br><button data-toggle="collapse" data-target="#demo10">See Abstract</button><br>

            <div id="demo10" class="collapse">
            During the lifecycle of a software project, software artifacts constantly change. A change should be peer-reviewed to ensure the software quality. To maximize the benefit of review, the reviewer(s) should be chosen appropriately. However, choosing the right reviewer(s) might not be trivial especially in large projects. Researchers developed different methods to recommend reviewers. In this study, we introduce a novel approach for reviewer recommendation problem. Our approach utilizes the traceability graph of a software project and assigns a know-about score to each developer, then recommends the developers who have the maximum know-about score for an artifact. We tested our approach on an open source project and achieved top-3 recall of 0.85 with an MRR (mean reciprocal ranking) of 0.73.
        </div>
        </div>
    </li>
    <br>
    <li>
        <div style="text-align: justify">
            <a href="https://www.sciencedirect.com/science/article/pii/S0164121219301347?dgcid=author">Aligning software
                engineering education with industrial needs: a meta-analysis </a>
            <br><i>Vahid Garousi, Görkem Giray, Eray Tüzün, Cagatay Catal, Michael Felderer</i>
            <br>Journal of Systems and Software,2019
            <br><button data-toggle="collapse" data-target="#demo11">See Abstract</button><br>

            <div id="demo11" class="collapse">
             <br>Context <br>
            According to various reports, many software engineering (SE) graduates often face difficulties when beginning their careers, which is mainly due to misalignment of the skills learned in university education with what is needed in the software industry.

             <br>Objective <br>
            Our objective is to perform a meta-analysis to aggregate the results of the studies published in this area to provide a consolidated view on how to align SE education with industry needs, to identify the most important skills and also existing knowledge gaps.

             <br>Method <br>
            To synthesize the body of knowledge, we performed a systematic literature review (SLR), in which we systematically selected a pool of 35 studies and then conducted a meta-analysis using data extracted from those studies.

             <br>Results <br>
            Via a meta-analysis and using data from 13 countries and over 4,000 data points, highlights of the SLR include: (1) software requirements, design, and testing are the most important skills; and (2) the greatest knowledge gaps are in configuration management, SE models and methods, SE process, design (and architecture), as well as in testing.

             <br>Conclusion <br>
            This paper provides implications for both educators and hiring managers by listing the most important SE skills and the knowledge gaps in the industry.
        </div>
        </div>
    </li>
    <br>
    <li>
        <div style="text-align: justify">
            <a
                href="https://www.researchgate.net/publication/330222041_Catching_up_with_Method_and_Process_Practice_An_Industry-Informed_Baseline_for_Researchers">Catching
                up with Method and Process Practice: A new Baseline for Researchers </a>
            <br><i>HELENA Consurtium</i>
            <br>International Conference on Software Engineering in Practice, 2019
            <br><button data-toggle="collapse" data-target="#demo13">See Abstract</button><br>

            <div id="demo13" class="collapse">
            Software development methods are usually not applied by the book. Companies are under pressure to continuously deploy software products that meet market needs and stakeholders’ requests. To implement efficient and effective development processes, companies utilize multiple frameworks, methods and practices, and combine these into hybrid methods. A common combination contains a rich management framework to organize and steer projects complemented with a number of smaller practices providing the development teams with tools to complete their tasks. In this paper, based on 732 data points collected through an international survey, we study the software development process use in practice. Our results show that 76.8% of the companies implement hybrid methods. Company size as well as the strategy in devising and evolving hybrid methods affect the suitability of the chosen process to reach company or project goals. Our findings show that companies that combine planned improvement programs with process evolution can increase their process’ suitability by up to 5%.
        </div>
        </div>
    </li>
    <br>
    <li>
        <div style="text-align: justify">
            <a href="https://www.sciencedirect.com/science/article/pii/S0164121218302565">Adopting Integrated
                Application Lifecycle Management within a Large-Scale Software Company: An Action Research Approach </a>
            <br><i>Eray Tuzun, Bedir Tekinerdogan, Yagup Macit, Kursat Ince</i>
            <br>Journal of Systems and Software, 2018
            <br><button data-toggle="collapse" data-target="#demo14">See Abstract</button><br>

            <div id="demo14" class="collapse">
            <br>Context<br>
            Application Lifecycle Management (ALM) is a paradigm for integrating and managing the various activities related to the governance, development and maintenance of software products. In the last decade, several ALM tools have been proposed to support this process, and an increasing number of companies have started to adopt ALM.

            <br>Objective<br>
            We aim to investigate the impact of adopting ALM in a real industrial context to understand and justify both the benefits and obstacles of applying integrated ALM.

            <br>Method<br>
            As a research methodology, we apply action research that we have carried out within HAVELSAN, a large-scale IT company. The research was carried out over a period of seven years starting in 2010 when the ALM initiative has been started in the company to increase productivity and decrease maintenance costs.

            <br>Results<br>
            The paper presents the results of the action research that includes the application of ALM practices. The transitions among the different steps are discussed in detail, together with the identified obstacles, benefits and lessons learned.

            <br>Conclusions<br>
            Our seven-year study shows that the adoption of ALM processes is not trivial and its success is related to many factors. An important conclusion is that a piecemeal solution as provided by ALM 1.0 is not feasible for the complex process and tool integration problems of large enterprises. Hence the transition to ALM 2.0 was found necessary to cope with the organizational and business needs. Although ALM 2.0 appeared to be a more mature ALM approach, there are still obstacles that need attention from both researchers and practitioners.
        </div>
        </div>
    </li>
    <br>
    <li>
        <div style="text-align: justify">
            <a href="https://doi.org/10.1049/iet-sen.2018.5144">An Auction-Based Serious Game for Bug Tracking</a>
            <br><i>Cagdas Usfekes, Eray Tuzun, Murat Yılmaz, Yagup Macit, Paul Clarke</i>
            <br>IET Software, 2019
            <br><button data-toggle="collapse" data-target="#demo15">See Abstract</button><br>

            <div id="demo15" class="collapse">
            Today, one of the challenges in software engineering is utilising application lifecycle management (ALM) tools effectively in software development. In particular, it is hard for software developers to engage with the work items that are appointed to themselves in these ALM tools. In this study, the authors have focused on bug tracking in ALM where one of the most important metrics is mean time to resolution that is the average time to fix a reported bug. To improve this metric, they developed a serious game application based on an auction-based reward mechanism. The ultimate aim of this approach is to create an incentive structure for software practitioners to find and resolved bugs that are auctioned where participants are encouraged to solve and test more bugs in less time and improve quality of software development in a competitive environment. They conduct hypothesis tests by performing a Monte Carlo simulation. The preliminary results of this research support the idea that using a gamification approach for an issue tracking system enhances the productivity and decreases mean time to resolution.
        </div>
        </div>
    </li>
    <br>
    <li>
        <div style="text-align: justify">
            <a href="https://arxiv.org/abs/1812.01954">Closing the gap between software engineering education and
                industrial needs </a>
            <br><i>Vahid Garousi, Görkem Giray, Eray Tüzün, Cagatay Catal, Michael Felderer</i>
            <br>IEEE Software
            <br><button data-toggle="collapse" data-target="#demo16">See Abstract</button><br>

            <div id="demo16" class="collapse">
            Many recent software engineering graduates often face difficulties when beginning their professional careers, due to misalignment of the skills learned in their university education with what is needed in industry. In this article, we report a literature review of the studies that have been done to make improvements on this issue.
        </div>
        </div>
    </li>
    <br>
    <li>
        <div style="text-align: justify">
            <a href="https://link.springer.com/chapter/10.1007/978-3-319-97925-0_16">Adopting Augmented Reality for the
                Purpose of Software Development Process Training and Improvement: An Exploration </a>
            <br><i>İpek Ohri, İrem Öge, Bora Orkun, Murat Yılmaz, Eray Tüzün, Paul Clarke, RV O’Connor</i>
            <br>European Conference on Software Process Improvement, 195-206
            <br><button data-toggle="collapse" data-target="#demo17">See Abstract</button><br>

            <div id="demo17" class="collapse">
            Augmented reality (AR) is a technological field of study that bridges the physical and digital world together with a view to improving user experience. AR holds great potential to change the delivery of software services or software process improvement by utilizing a specific set of components. The purpose of this exploratory study is to propose an integration framework to support AR for improving the onboarding process, notably in introducing new hires to the development process while performing their daily tasks. In addition, it also aims to enhance the software development workflow process using AR. Similar to a GPS device that can guide you from point A to point B, our goal is to create software artifacts like navigation components where software teams may benefit from digitally enhanced working conditions provided using AR. After conducting a review in the literature, we confirmed that there is lack of studies about the combination of augmented reality with software engineering disciplines for onboarding. In this paper, we formalized our approach based on the benefits of AR. Ultimately; we propose an AR-based preliminary model for improving the software development process.
        </div>
        </div>
    </li>
    <br>
    <li>
        <div style="text-align: justify">
            <a href="https://www.researchgate.net/publication/320596390_IoT_System_Development_Methods">IoT System
                Development Methods </a>
            <br><i>Görkem Giray, Bedir Tekinerdogan, Eray Tüzün</i>
            <br>Internet of Things: Challenges, Advances and Applications, CRC Press, 2018 (Book Chapter)
            <br><button data-toggle="collapse" data-target="#demo18">See Abstract</button><br>

            <div id="demo18" class="collapse">
            This chapter presents an overview of system development methods (SDMs) dedicated for Internet of Things (IoT) systems. It summarizes IoT SDMs along with their process flows represented using Business Process Model and Notation. The chapter presents the characterization of these methods using the evaluation criteria. The objective of an IoT SDM is to guide a project team in developing and combining these components in order to be able to fulfill user requirements. SDM is preferred over the "software development method" concept since an IoT system encompasses many software, hardware, and communication components. An important aspect in IoT is that changes in the properties of a thing and its corresponding virtual entity need to be synchronized. The IoT Methodology is a generic, lightweight method built on iterative prototyping and Lean start-up approaches. Ignite provides guidance for developing IoT services and software components for IoT devices from a business and project management perspective; however, it does not provide a low-level, technical guidance.
        </div>
        </div>
    </li>
    <br>
    <li>
        <div style="text-align: justify">
            <a
                href="https://www.researchgate.net/publication/322272564_Adopting_the_Essence_Framework_to_Derive_a_Practice_Library_for_the_Development_of_IoT_Systems">Adopting
                the Essence Framework to Derive a Practice Library for the Development of IoT Systems </a>
            <br><i>Görkem Giray, Bedir Tekinerdogan, Eray Tüzün</i>
            <br>Connected Environments for the Internet of Things, Challenges and Solutions, Springer International
            Publishing, 2018 (Book Chapter)
            <br><button data-toggle="collapse" data-target="#demo19">See Abstract</button><br>

            <div id="demo19" class="collapse">
            The Internet of Things (IoT) is a global network of smart devices which enables these objects to collect and exchange data. Research in the IoT is still progressing, and it is now being applied in various domains. One of the key observations is that the development of IoT systems is not trivial and needs to be carefully managed to meet the required functional and quality concerns. Due to the heterogeneous aspects including software, hardware, and communication, developing the IoT systems implies various challenges that need to be explicitly considered in the development process and successfully resolved. Unfortunately, less focus has been provided so far on the development methods for the IoT systems. To address the particular IoT development concerns, we analyze and discuss the existing approaches that target the development of IoT systems. For this purpose, we use the Essence Framework, which has been recently developed as a framework for modeling various kinds of software development practices and methods. We propose an initial practice library, which can be used to develop and/or tailor project-specific IoT system development methods.
        </div>
        </div>
    </li>
    <br>
    <li>
        <div style="text-align: justify">
            <a
                href="https://www.researchgate.net/publication/322697487_Modeling_Software_Product_Line_Engineering_with_Essence_Framework">Modeling
                Software Product Line Engineering with Essence Framework </a>
            <br><i>Eray Tüzün, Görkem Giray, Bedir Tekinerdogan, Yagup Macit</i>
            <br>International Journal of Informatics Technologies, 2018
            <br><button data-toggle="collapse" data-target="#demo20">See Abstract</button><br>

            <div id="demo20" class="collapse">
            Although several software product line engineering (SPLE) methods have been described in the literature, adopting these methods in practice is often not straightforward. Thorough understanding of the methods and their artefacts is necessary to apply the methods in a proper manner, and likewise realize the expected goals of SPLE. Recently the Essence framework has been proposed to model the essential elements of a method and to support the modeling of a broad set of software development methods including plan-driven methods and agile methods. So far, the Essence framework has been applied to single system development methods and not yet for SPLE methods. To enhance the understanding of SPLE methods and support a vision for tailoring SPLE methods, we provide a mapping of an SPLE method to the Essence framework. We present experiences about modeling an SPLE method using the Essence framework within the industrial context of Havelsan.
        </div>
        </div>
    </li>
    <br>
    <li>
        <div style="text-align: justify">
            <a href="https://arxiv.org/abs/1805.08894">Are Computer Science and Engineering Graduates Ready for the
                Software Industry? Experiences from an Industrial Student Training Program </a>
            <br><i>Eray Tuzun, Hakan Erdogmus and Izzet Gokhan Ozbilgin</i>
            <br>International Conference in Software Engineering SEET 2018 (Acceptance rate <25%)
            <br><button data-toggle="collapse" data-target="#demo21">See Abstract</button><br>

            <div id="demo21" class="collapse">
            It has  been  50  years  since  the  term  “software  engineering”  was coined  in  1968  at  a  NATO  conference.  The  field  should  be relatively   mature   by   now,   with   most   established   universities coveringcore  software  engineering  topics  in  their  Computer Science   programs   and   others   offering   specialized   degrees. However,  still  many  practitioners  lament  a  lack  of  skills  in  new software   engineering   hires.   With   the   growing   demand   for software  engineers  from  the  industry,  this  apparent  gap  becomes more and more pronounced. One corporate strategy to address this gap   is   for   the   industry   to   develop   supplementary   training programs   before   the   hiring   process,   which   could   also   help companiesscreen  viable  candidates.In  this  paper,  we  report  on our  experiences  and  lessons  learned  in conducting  a  summer school  program  aimed  at  screening  new  graduates,  introducing them to core  skills relevant  to  the  organization  and industry,  and assessing  their  attitudes  toward  mastering  those  skills  before  the hiring   process   begins.   Our   experiencesuggests   that   such initiatives can be mutually beneficial for new hires and companiesalike.  We  support  this  insight  with  pre-and  post-training  data collected  from  the  participants  during  the  first  edition  of thesummer  school  and  a  follow-up  questionnaire  conducted  after  a year  with  the participants,  50%  of  whom werehired  by  the company shortly after the summer school.
        </div>
        </div>
            </li>
            <br>
            <li>
        <div style="text-align: justify">
            <a href="https://doi.org/10.1016/j.infsof.2014.12.007">Empirical evaluation of a decision support model for adopting software product line engineering </a>
            <br><i>Eray Tuzun, Bedir Tekinerdogan, Mert Emin Kalender, Semih Bilgen</i>
            <br>Information and Software Technology
            <br><button data-toggle="collapse" data-target="#demo50">See Abstract</button><br>

            <div id="demo50" class="collapse">
Context: The software product line engineering (SPLE) community has provided several different approaches for assessing the feasibility of SPLE adoption and selecting transition strategies. These approaches usually include many rules and guidelines which are very often implicit or scattered over different publications. Hence, for the practitioners it is not always easy to select and use these rules to support the decision making process. Even in case the rules are known, the lack of automated support for storing and executing the rules seriously impedes the decision making process. 
Objective: We aim to evaluate the impact of a decision support system (DSS) on decision-making in SPLE adoption. In alignment with this goal, we provide a decision support model (DSM) and the corresponding DSS.
Method: First, we apply a systematic literature review (SLR) on the existing primary studies that discuss and present approaches for analyzing the feasibility of SPLE adoption and transition strategies. Second, based on the data extraction and synthesis activities of the SLR, the required questions and rules are derived and implemented in the DSS. Third, for validation of the approach we conduct multiple case studies.
Results: In the course of the SLR, 31 primary studies were identified from which we could construct 25 aspects, 39 questions and 312 rules. We have developed the DSS tool Transit-PL that embodies these elements.
Conclusions: The multiple case study validation showed that the adoption of the developed DSS tool is justified to support the decision making process in SPLE adoption.
        </div>
        </div>
            </li>
            <br>
            <li>
        <div style="text-align: justify">
            <a href="https://doi.org/10.1016/j.infsof.2014.09.008">Analyzing impact of experience curve on ROI in the software product line adoption process </a>
            <br><i>Eray Tuzun, Bedir Tekinerdogan</i>
            <br>Information and Software Technology
            <br><button data-toggle="collapse" data-target="#demo51">See Abstract</button><br>

            <div id="demo51" class="collapse">
Context:
Experience curve is a well-known concept in management and education science, which explains the phenomenon of increased worker efficiency with repetitive production of a good or service.

Objective:
We aim to analyze the impact of the experience curve effect on the Return on Investment (ROI) in the software product line engineering (SPLE) process.

Method:
We first present the results of a systematic literature review (SLR) to explicitly depict the studies that have considered the impact of experience curve effect on software development in general. Subsequently, based on the results of the SLR, the experience curve effect models in the literature, and the SPLE cost models, we define an approach for extending the cost models with the experience curve effect. Finally, we discuss the application of the refined cost models in a real industrial context.

Results:
The SLR resulted in 15 primary studies which confirm the impact of experience curve effect on software development in general but the experience curve effect in the adoption of SPLE got less attention. The analytical discussion of the cost models and the application of the refined SPLE cost models in the industrial context showed a clear impact of the experience curve effect on the time-to-market, cost of development and ROI in the SPLE adoption process.

Conclusions:
The proposed analysis with the newly defined cost models for SPLE adoption provides a more precise analysis tool for the management, and as such helps to support a better decision making.
        </div>
        </div>
            </li>
            <br>
            <li>
        <div style="text-align: justify">
            <a href="https://ieeexplore.ieee.org/document/5291914">Using continuous integration and automated test techniques for a robust C4ISR system </a>
            <br><i>H. Mehmet Yuksel, Eray Tuzun, Erdogan Gelirli, Emrah Biyikli, Buyurman Baykal</i>
            <br>2009 24th International Symposium on Computer and Information Sciences
            <br><button data-toggle="collapse" data-target="#demo52">See Abstract</button><br>

            <div id="demo52" class="collapse">
Context:
We have used CI (Continuous Integration) and various software testing techniques to achieve a robust C4ISR (Command, Control, Communications, Computers, Intelligence, Surveillance, and Reconnaissance) multi-platform system. Because of rapid changes in the C4ISR domain and in the software technology, frequent critical design adjustments and in turn vast code modifications or additions become inevitable. Defect fixes might also incur code changes. These unavoidable code modifications may put a big risk in the reliability of a mission critical system. Also, in order to stay competitive in the C4ISR market, a company must make recurring releases without sacrificing quality.

Objective:
We have designed and implemented an XML driven automated test framework that enabled us developing numerous high quality tests rapidly.

Method:
While using CI with automated software test techniques, we have aimed at speeding up the delivery of high quality and robust software by decreasing integration procedure, which is one of the main bottleneck points in the industry. 

Conclusions:
This work describes how we have used CI and software test techniques in a large-scaled, multi-platform, multi-language, distributed C4ISR project and what the benefits of such a system are.
        </div>
        </div>
            </li>
            <br>
            </ul>
