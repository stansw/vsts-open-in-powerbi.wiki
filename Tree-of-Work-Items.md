Tree queries can be used to import complete hierarchy tree of work items.
Working with hierarchies in Power BI requires special modelling pattern.
Power Bi file produced by the extension already implements these pattern for you so that you can create roll-up style reports right after you load the data.

The pattern consists of a `Hierarchy Path` column created with DAX `PATH` function...
```
Hierarchy Path = PATH('Work Items'[ID], 'Work Items'[Parent ID])
```
and a set of `Hierarchy Level` columns from 1 to 5.
If you need you can add more levels manually.
```
Hierarchy Level 1 = LOOKUPVALUE([Title], [ID], PATHITEM([Hierarchy Path], 1, INTEGER))
```

Once level columns are defined they can be turned into hierarchy and used in reports such as the example report included in the Power BI file.
You can learn more about visualizing hierarchical data from the Power BI sites referenced in Resources.

![Walkthrough](https://raw.githubusercontent.com/stansw/vsts-open-in-powerbi/master/Doc/tree_example.png)

#### Resources
* [Power BI: Visual hierarchies and drill-down behavior](https://powerbi.microsoft.com/en-us/guided-learning/powerbi-learning-3-11g-visual-hierarchies-drilling/)
* [Power BI: Drill down in a visualization in Power BI](https://powerbi.microsoft.com/en-us/documentation/powerbi-service-drill-down-in-a-visualization/)
* [Team Services: Tree of Work Items](https://www.visualstudio.com/en-us/docs/work/track/using-queries#tree-query)