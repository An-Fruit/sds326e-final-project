# Notes

- report is `final_report.Rmd`

# TA Feedback (post proposal)

Q1 and Q3 look a bit redundant. Your clustering uses delay_months, the same
variable that is your main predictor in Q1, so the clusters will largely be sorted
by delay history and finding that default rates differ across them mostly restates
Q1. In Q3 you could maybe remove delay_months.

Also at this stage we were expecting a bit more analysis
(even if preliminary) but no worries you seem on the right track.

# TA Feedback (post presentation)

Motivation is clear but could have been argued better (17/20)

Presentation is well done but sometimes graphs are too small and some slides feel a bit contentless (20/25)

Research questions are clear and well presented (18/20)

Statistical methodology is correct and results are interpreted correctly (18/20)

Improvements from the proposal are all reported (15/15)

Suggestion: in Q3 test whether the two clusters really differ in default (chi-square with Cramér's V, and a CI on each cluster's rate) and whether cluster membership adds anything to the Q1 logistic model. Add CIs for the AUC differences in Q2.
