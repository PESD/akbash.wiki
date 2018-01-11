This page will offer an overview of how the Business Process Management (BPM) app of Akbash works.

# Processes, Activities, and Tasks

The **Process**, **Activity** and **Task** models all define how a Workflow should behave. A **Process** is the container, **Activity** defines the flow of a process and **Task** defines the actual code to be run. 

The **Process** is the overall container for everything (For example a *New Hire Process*). A *Process* has a name, one or more **ProcessCategory** to be included in, and defines what the starting **Activity** is.

A **Process** will have multiple **Activity** objects. An **Activity** consists of a name, a group of one or more **Task** objects and an optional reference to one or more child **Activity** objects.

A **Task** contains a name, the name of a method to run the task, and the task type (defines if a task will be controlled by the user or auto run in the job engine).

# Workflows, WorkflowActivities, and WorkflowTasks

**Workflow**, **WorkflowActivity**, and **WorkflowTask** are basically instances of **Process**, **Activity** and **Task**.

A Workflow links a **Process** to a **Person**. It also has a status field, a reference to any akjob **Job** objects associated with it, created_by, created_date, completed_by, and completed_date.

When a **Workflow** is created, it creates **WorkflowActivity** objects based on all **Activity** objects linked to the **Process**. It links the **Workflow** to an **Activity** and keeps track of its own status, completed dates/user, and any associated **WorkflowTask** objects.

When a **WorkflowActivity** is created, it creates **WorkflowTask** objects based on all **Task** objects linked to the **Activity**. It links the **WorkflowActivity** to a **Task** and keeps track of its own status.

# How it works

Its easy to think of **Process**, **Activity**, and **Task** as classes and **Workflow**, **WorkflowActivity**, and **WorkflowTask** as instances.

For example:

An HR user wants to start a *New Hire Process* on a newly hired employee named *Jon Snow*. On the front-end, they will select *Jon Snow* from the New Hire screen, and select *New Hire Process* from the Process dropdown. The system will then create a **Workflow** object that links *Jon Snow* and the *New Hire Process*. It will then iterate through all of the *New Hire Process*'s **Activity** and **Task** objects and create corresponding **WorkflowActivity** and **WorkflowTask** objects. When the first **WorkflowActivity** completes, it will mark itself as 'Complete' and activate the next **WorkflowActivity** based on it's parent **Activity**'s child **Activity**(s). Every time a **WorkflowActivity** completes, the **Workflow** will iterate through all of its **WorkflowActivity** objects to check and see if all activities were completed. If so, the **Workflow** will mark itself as 'Complete'.


