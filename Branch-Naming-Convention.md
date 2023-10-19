## General Format
`label/[TaskNumber]_Component/[sub-task-number]_sub-task`


### Example:


* Consider a new component, the air pressure sensor
* Looking at the [air pressure sensor issue](https://github.com/DallasFormulaRacing/DataAcquisition2.0/issues/4) on the project board, we can deduct the following:
  * **Issue ID Number**: 4 — found next to the title, denoted by `#`
  * **Labels**: This is a feature, and this is a deliverable
  * Since this is a deliverable, there are linked issues for sub-tasks
* Branching from `develop`, our sub-task branches can be:
  * `feature/4_AirPressure/1_refactor-interface`
  * `feature/4_AirPressure/2_get-valid-data`


<br /> <br /> 
## Flag Labels
* `feature/`
* `refactor/`
* `bug/`


<br /> <br /> 
## Summary

* Pre-pend the associated flag label.
* Separate the issue number and task name with an underscore `_`
* For the task field, use Camel Case
* For the sub-task field, use hyphens `-`


<br /> <br />
## Things to Keep in Mind
* Using slashes `/` in branch names makes a nice drop-down structure of your branches on your git GUI application 🎊
* Auto-generated numbers from creating an issue will ensure we always have unique branch names. Our efforts will be associated with the correct issue accordingly in the long-term
* Issues are found in the project board
* There will be an overarching Issue dedicated to the deliverable of a component, containing sub-issues
* Branch from `develop` to create a new branch for any task/sub-task