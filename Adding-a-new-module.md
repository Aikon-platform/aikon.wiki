## Adding a New Task Module

To add a new task (e.g., `transcription`), create the following structure:

```
front/app/
└── transcription/
    ├── models/       # (optionnal) If new module extend database model
    ├── __init__.py
    ├── forms.py      # TranscriptionForm with get_api_parameters()
    ├── utils.py      # prepare_request(), process_results(), prepare_documents(), etc.
    ├── views.py      # receive_transcription_notification()
    ├── tasks.py      # Celery tasks for result processing (optional)
    └── urls.py
```

### Required implementations

**forms.py**
```python
class TranscriptionForm(forms.Form):
    language = forms.ChoiceField(choices=[...])
    
    def get_api_parameters(self):
        return {"language": self.cleaned_data.get("language")}
```

**utils.py**
```python
def prepare_request(witnesses, treatment_id, parameters=None):
    return tasking.prepare_request(
        witnesses, treatment_id, prepare_document, "transcription", parameters or {}
    )

def prepare_document(document, **kwargs):
    # Convert document to API format
    return [{"type": "iiif", "src": ..., "uid": ...}]

def process_results(data, completed=True):
    # Handle API response, save results
    pass
```

**views.py**
```python
@csrf_exempt
def receive_transcription_notification(request):
    response, status_code = receive_notification(request)
    return JsonResponse(response, status=status_code, safe=False)
```

**Register in settings:**
```python
# config/settings.py
ADDITIONAL_MODULES = ["regions", "similarity", "vectorization", "transcription"]
```

**Register form in TreatmentForm:**
```python
# webapp/forms/treatment.py
form_mapping = {
    # ...
    "transcription": TranscriptionForm,
}
```