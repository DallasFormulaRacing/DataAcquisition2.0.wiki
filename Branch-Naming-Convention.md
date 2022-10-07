## General Format
`label/[TaskNumber]_Component/[sub-task-number]_sub-task`


### Seems clunky at first... but it's not that bad! Here is an example:


* Consider a new component, the air pressure sensor
* Looking at the [air pressure sensor issue](https://github.com/DallasFormulaRacing/DataAcquisition2.0/issues/4) on the project board, we can deduct the following:
  * **Issue ID Number**: 4 — found next to the title, denoted by `#`
  * **Labels**: This is a feature, and this is a deliverable
  * Since this is a deliverable, there are linked issues for sub-tasks
* Branching from `develop`, our task branch will be `feature/4_AirPressure/deliverable`
  * For any task that you are committed to on Monday, this is your sandbox
* Branching from `feature/4_AirPressure/deliverable`, our sub-task branches will be:
  * `feature/4_AirPressure/1_refactor-interface`
  * `feature/4_AirPressure/2_get-valid-data`
* You should now have a nice drop-down structure of your branches on your git GUI application 🎊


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
* Be sure to append `/deliverable` to a component task branch's name. A name such as `feature/4_AirPressure` will conflict with any names appended after an additional slash `/` — ERROR
* Auto-generated numbers from creating an issue will ensure we always have unique branch names. Our efforts will be associated with the correct issue accordingly in the long-term
* Issues are found in the project board
* There will be an overarching Issue dedicated to the deliverable of a component, containing sub-issues for representing code-specific sub-tasks
* Branch from `develop` to create a `/deliverable` branch for your dedicated component
* For sub-tasks, branch from `/deliverable` to create a branch for your sub-task of that component