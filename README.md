# Problem Set 5 -- What Is 93% Accuracy Worth?

A vendor sold a loan default model on 93% accuracy when 93% of applicants never default. I tested what that number really means and found the threshold the model should decline at. This is my recommendation to the head of risk.

I'd sign, but not because of the 93% accuracy figure and not at the usual 0.5 threshold. On my test set a null model that approves everyone is already 92.7% accurate so accuracy can't tell a model that learned nothing from a good one, and at 0.5 my LASSO logistic model only reaches 93.97% because it catches just 76 defaults and misses 186. Its worth shows up in cost because approving everyone costs 0.0437 of principal per applicant and the model at my threshold costs 0.0194, which is less than half. A random forest didn't beat it and McNemar's test (p = 0.0117) shows the cheaper logistic model is more accurate, and it's easier to explain to a regulator.

I recommend declining any application with a predicted chance of default of 0.144 or more. This assumes a default loses 60% of principal and a wrongly declined good applicant costs 10%, which is the 8% interest margin plus 2% for complaints and lost future business, so a default costs 6 times as much and the general rule is to decline above 1 / (1 + cost ratio). At 0.144 the model catches 200 defaults and wrongly declines 328 good applicants, and the calibration check showed its probabilities match real default rates so the threshold holds up.

The one thing that would change my answer is the real loss on a default because if the lender loses much less than 60% the cost ratio falls and the threshold should go up.
