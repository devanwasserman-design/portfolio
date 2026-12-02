# Can a Team of Trees Beat One Tree?

**The business question:** Can we predict customer churn more accurately than with a single decision tree?

**What I did:** I trained a random forest in Python: hundreds of decision trees that each vote on whether a customer will leave, and the majority wins.

**What I found:** The forest was more accurate on new customers than a single tree, because the individual trees' mistakes tend to cancel out.

**Why it matters:** Better predictions mean the company calls the right customers and wastes less money on the wrong ones.

**Tools:** Python, pandas, scikit-learn (RandomForestClassifier)
