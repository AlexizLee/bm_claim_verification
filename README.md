# Biomedical Claim Verification and Revision
## Abstract
Although LLMs are often used to assess whether a biomedical claim is supported
by scientific evidence, they can give an incorrect verdict. So, this paper asks if
adding a verification pipeline can improve the accuracy. The verification pipeline
retrieves the relevant biomedical abstracts, scores each of the abstract, and decides
whether to keep or revise Qwen’s initial verdict based on one of three revision
rules. Then, this paper compares accuracy and macro-F1 score of verdict using
Qwen-only and three revision rules (Max Margin, Threshold, Vote) on 300 SciFact
validation claims. Max margin rule increased both accuracy (45% to 53%) and
macro-F1 (39.26% to 47.71%) the most. Threshold rule increased accuracy by the
same amount but increased macro-F1 score slightly less. However, none of the
revision rules improved the accuracy on claims without annotated gold evidence.
