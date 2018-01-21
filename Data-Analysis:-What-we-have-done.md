# Association Rules
# Decision Trees
## Python: scikit-learn DecisionTreeClassifier
* must use continuous input features and categorical/discrete classes
* I interchangeably use the terms "classes" and "labels" (seen in code below)
### Example code:
```{python}
# create classifier with input parameters
clf_gini = tree.DecisionTreeClassifier(criterion = "gini", random_state = 100,
                               max_depth=3, min_samples_leaf=5)
# train tree on data
clf_gini.fit(features, labels)

# create picture of tree, important parameters are: feature_names, class_names
dot_data = tree.export_graphviz(clf_gini, out_file=None,
                         feature_names=features.columns.values,
                         class_names=class_names,
                         filled=True, rounded=True,
                         special_characters=True)
# graph tree
graph = graphviz.Source(dot_data)

# write graphed tree to file
graph.render("test_tree")
```
### Input parameters of interest
#### Classficiation parameters
See [sklearn documentation page](http://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeClassifier.html#sklearn.tree.DecisionTreeClassifier)
* **criterion:** way of choosing branching nodes. gini or entropy
* **random_state:** seed for RNG
* **max_depth, min_samples_leaf, etc:** the min/max parameters are mostly used to decide when to stop branching the tree or speed up tree creation (at the cost of accuracy)

#### Graphing parameters
* **feature_names:** list of column names of the dataframe of feature variables (in our case, point names)
* **class_names:** ordered list of possible classifications. Such as ["(92-94]","(94-97]","(97-100]"] if the classification is a binned continuous value. Could also be ["low","medium","high"]. Has to match the number of unique values in the list of labels, but not the values themselves. So you could have the classification values fall into the bins (92-94],(94-97], and (97-100], then use the class_names=["low","medium","high"]. Just make sure they are ordered so that they line up alphabetically/numerically ascending.

## R: rpart 
* make sure method="class" parameter is included in rpart call to create classification tree rather than regression tree
* impossibly slow with continuous data - must bin everything
* can include categorical data (enumerated data in our DB)
* must specify by name which columns are used as features (might be some way around this, I didn't pursue)
### Example code:
```{r}
# classify the "EV.RMG07.V" col of the "binned_data" dataframe based on the values of the "EV.RMG06.V" col
test_tree = rpart(binned_data$EV.RMG07.V ~ binned_data$EV.RMG06.V, method = "class", data=binned_data)
```