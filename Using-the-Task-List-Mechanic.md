This requires objects templated out of 3 blueprints:
* BP_TaskList 
* BP_TaskListWidget
* BP_ObjectWithTaskList

The BP_ObjectWithTaskList creates an instance of the BP_TaskList, full of instructions for the Object to follow.
BP_TaskListWidget is created when the user wants to alter the task list.