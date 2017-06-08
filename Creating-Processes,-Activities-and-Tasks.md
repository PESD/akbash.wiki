Currently, we do not have a web interface to create processes, activities and tasks. For now, this is handled programmatically through a script `scripts/create_processes.py`.

*Warning: Running this script will wipe out any existing Processes, Activities, Tasks, Workflows, WorkflowActivities and WorkflowTasks.*

To run this script:

```
python manage.py runscript create_processes
```

If there is an error, you can debug by enabling traceback:

```
python manage.py runscript create_processes --traceback
```