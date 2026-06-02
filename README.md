# Decision Trees

Decision tree classification on two healthcare datasets.

## Scripts

| Script | Dataset | Task |
|--------|---------|------|
| DT Drug200.py | drug200.csv | classify the correct drug type for a patient |
| DT diabetes.py | diabetes.csv | predict diabetes diagnosis |

## How It Works

A decision tree recursively splits the data by finding the feature and threshold that most reduces impurity (Gini index) at each node. The result is a hierarchy of if-else rules that you can follow from root to leaf to understand why a particular prediction was made — which makes it one of the more interpretable classifiers available.

The main risk is overfitting: a fully grown tree will memorize the training data. Depth is limited to prevent this. The diabetes model uses max_depth = 4, chosen by comparing validation accuracy across depths.

## Results

![Decision tree structure](output/dt_diabetes_tree.png)

Glucose is the root split, which aligns with it being the primary clinical indicator for diabetes. The tree is shallow enough to read and understand in full, which is one of the reasons decision trees are common in medical settings where decisions need to be explainable.

![Feature importance](output/dt_diabetes_importance.png)

Glucose, BMI, and Age account for most of the model's discriminative power. The remaining features contribute relatively little, suggesting a simpler 3-feature model would perform comparably.
