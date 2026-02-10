# Treatment workflow

How are computer vision tasks managed in the app ?

Treatment launching implies:
- creating a new entry in the `webapp_treatment` DB table
- launching a Celery task that communicates with the computer vision API
- handle API results returned by the Celery task

## TLDR 

```
1. User submits TreatmentCreate form
2. TreatmentForm.save() → Treatment object saved to database
3. Django post_save signal fires: treatment_post_save()
4. treatment_post_save() queues Celery task: launch_task.delay(instance)
5. Celery worker picks up launch_task asynchronously
6. launch_task() calls treatment.start_task(witnesses)
7. treatment.start_task() makes HTTP POST to external API
8. API responds with tracking_id and status → "STARTED"
9. treatment.process_results(): handle notifications from the API
10. process_task_results(): handle task-specific processing after a treatment has completed.
```

## `TreatmentCreate`: the view to create a new treatment

```python
class TreatmentCreate(AbstractRecordCreate):
    model = Treatment                             # the database class in which to create an object
    form_class = TreatmentForm                    # the form to use: `TreatmentForm`
    template_name = "webapp/treatment_form.html"  # the HTML template to use
```

## `TreatmentForm`: the actual form view

It handles:
- **validation**: Ensures `document_set` and `task_type` are provided, validates subforms
- **data transformation**: Converts subform data into api_parameters JSON (via `_populate_instance()`)
- **dynamic fields**: Adds task-specific subform fields based on `task_type`
- **prefilling**: Pre-populates fields from GET parameters
- **saving**: the new Treatment object is saved to database.

The form does not trigger the task. It just collects and validates the parameters needed to start it later.

## `treatment_post_save()`: launch the Celery task

```python
from django.db.models.signals import post_save

@receiver(post_save, sender=Treatment)
def treatment_post_save(sender, instance, created, **kwargs):
    if created:
        launch_task.delay(instance)
```

When `TreatmentForm.save()` saves the Treatment object to database, `treatment_post_save` is triggered using Django's `post_save` signal.

## `launch_task`: start executing a task asynchronously

Basically this is just a Celery wrapper for `Treatment.start_task`.

```python
# the code below is simplified
@celery_app.task
def launch_task(treatment):
    witnesses = treatment.get_witnesses()
    treatment.start_task(witnesses)
```

## `Treatment.start_task()`: communication with the CV API.

The role of `start_task()` is to trigger the task on the API side: 
- **prepare** HTTP request to the API and create URL parameters
- **launch** the task on the API side, using a POST request
- **set** values based on first API response. 
    - `Treatment.status` to "STARTED"
    - `Treatment.tracking_id` to the API-defined tracking ID.

## Notification system

API and AIKON's backend communicate through [webhooks](https://en.wikipedia.org/wiki/Webhook): HTTP requests sending several notifications between client and server during task execution.

TLDR: 
1. AIKON defines `notify` routes for the API to send updates
2. `Treatment.receive_notifications` receives the API notifications and updates task stats
3. `Treatment.on_task_success` is called once a task is finished.
 
<details>
<summary>The notification system in detail</summary>
On the AIKON side, we define a `notify` route to receive notifications from the API:

```python
path(
    f"{APP_NAME}/<task-name>/notify",
    receive_<task-name>_notification,
),
```

Each treatment type has a dedicated route and dedicated handler `receive_<task-name>_notification`. For example:

```python
# the route
path(
    f"{APP_NAME}/regions/notify",
    receive_regions_notification,
    name="notify-regions",
),
```

```python
# the handler
@csrf_exempt
def receive_regions_notification(request):
    """
    Receive results and notification from the API
    """
    response, status_code = receive_notification(request)
    return JsonResponse(response, status=status_code, safe=False)
```

All handlers communicate with `webapp.utils.tasking.receive_notification()`. This function 
- **parses** the JSON returned by the API
- **dispatches** the JSON to `Tratment.receive_notification`

`Treatment.receive_notification` updates the status and calls `Treatment.process_results()` (see below):

```python
    def receive_notification(self, event, data):
        """
        Called by the API when tasks events happen
        """
        if event == "STARTED":
            self.status = "IN PROGRESS"
            self.save()
            return True
        elif event == "PROGRESS":
            self.process_results(data, completed=False)
        elif event == "SUCCESS":
            # process_results@completed=True triggers task_success/task_error when achieved
            self.process_results(data)
        elif event == "ERROR":
            is_finished = data.get("completed", True)
            self.on_task_error(
                {
                    "notify": self.notify_email,
                    "error": data.get("message"),
                },
                completed=is_finished,
            )
        return True
```
</details>

## `Treatment.process_results`: handle the end of a task

`Treatment.process_results` is used to process the response of API notifications. If a task is completed, it is called with `completed=True`.

```python
    # simplified version of `Treatment.process_results`
    def process_results(self, data, completed=True):
        process_task_results(self.task_type, data, completed)
        if completed:
            self.on_task_success()
```

It calls `process_task_results` and `self.on_task_success`:

1. `self.on_task_success`

This is a function that 
- **updates** the `treatment.status`
- **saves** the updated `treatment` instance to database
- **sends** a response email
- **flashes** the completion notification on the HTML page.

2. `process_task_results`

This is the function that handles processing of the results (i.e., saving the annotations to an annotation server, inserting the similarities to a RegionPair table).

```python
def process_task_results(task_name, data, completed=True):
    try:
        module = importlib.import_module(f"{task_name}.utils")
        return getattr(module, "process_results")(data, completed)
    except (ImportError, AttributeError) as e:
        raise e
```

`process_task_results` 
- dynamically imports the proper handler for a treatment type
- executes the handler.

Each in AIKON, each treatment type is a module and has a `process_results` function: for example,
- `regions.utils.process_results`
- `similarity.utils.process_results`
- ...
