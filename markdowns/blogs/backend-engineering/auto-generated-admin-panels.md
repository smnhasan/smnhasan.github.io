---
title: "Auto-Generated Admin Panels Over Your Data Models"
parent: "Backend Engineering"
grand_parent: "Blog"
nav_order: 10
---

# Auto-Generated Admin Panels Over Your Data Models

## Learning Objectives
- Explain the cost of hand-building internal CRUD screens and when that cost isn't worth paying
- Wire an admin-panel-generator library to existing database models to get list/create/edit/delete screens for free
- Know when to customize or bypass the generated panel instead of fighting it

## Why This Matters
Nearly every backend eventually needs an internal tool: a way for a support agent, an operator, or an administrator to look up a record, fix a typo, or manually flag something without writing a one-off script. Hand-building that UI — a form per model, a table with pagination and search, delete confirmations — is real engineering effort spent on something that isn't the product. Admin-panel generators read your existing data models and produce list, detail, create, edit, and delete screens automatically, so that effort goes toward the product instead, with hand-built customization reserved for the few screens that actually need it.

## The Concept
An admin-panel generator introspects your existing model definitions — field names, types, relationships — and derives a UI from them: a list view with the right columns and basic filtering, a detail/edit form with the right input widget per field type (a dropdown for a foreign key, a checkbox for a boolean, a date picker for a datetime), and create/delete actions wired to the same models your application already uses. Because the panel is generated from the model rather than hand-coded, it stays in sync automatically as fields are added or removed — no separate admin-UI code to maintain in parallel with the schema.

The tool becomes worth deviating from at two points: read-only or computed fields that shouldn't be directly editable (a computed total, a hashed password), and actions that aren't plain CRUD (approving a request, triggering a refund) — most generators support registering custom actions or read-only field overrides for exactly this reason, so you're extending the generated panel rather than replacing it.

## Code Example
Consider an online learning platform whose support team needs to look up a student's enrollment, fix an incorrectly recorded course completion, or refund an enrollment fee — all without deploying custom internal tooling for each request.

```python
# models.py
from datetime import datetime
from typing import Optional

from sqlmodel import Field, SQLModel, Relationship


class Course(SQLModel, table=True):
    id: Optional[int] = Field(default=None, primary_key=True)
    title: str
    price_cents: int
    is_published: bool = False


class Enrollment(SQLModel, table=True):
    id: Optional[int] = Field(default=None, primary_key=True)
    student_email: str
    course_id: int = Field(foreign_key="course.id")
    enrolled_at: datetime = Field(default_factory=datetime.utcnow)
    completed_at: Optional[datetime] = None
    refunded: bool = False

    course: Course = Relationship()
```

```python
# admin.py
from sqladmin import Admin, ModelView
from fastapi import FastAPI
from sqlalchemy import create_engine

from models import Course, Enrollment

app = FastAPI()
engine = create_engine("postgresql://localhost/learning_platform")
admin = Admin(app, engine)


class CourseAdmin(ModelView, model=Course):
    column_list = [Course.id, Course.title, Course.price_cents, Course.is_published]
    column_searchable_list = [Course.title]
    form_excluded_columns = []  # every field is editable here — safe for this model


class EnrollmentAdmin(ModelView, model=Enrollment):
    column_list = [
        Enrollment.id,
        Enrollment.student_email,
        Enrollment.course,
        Enrollment.enrolled_at,
        Enrollment.completed_at,
        Enrollment.refunded,
    ]
    column_searchable_list = [Enrollment.student_email]
    # enrolled_at is set by the application logic, not by a support agent by hand
    form_excluded_columns = [Enrollment.enrolled_at]

    async def after_model_change(self, data, model, is_created, request):
        # Extension point: log every manual edit for audit purposes.
        if not is_created:
            print(f"admin edit: enrollment {model.id} modified via panel")


admin.add_view(CourseAdmin)
admin.add_view(EnrollmentAdmin)
```

With this in place, visiting `/admin` gives a support agent searchable tables for both `Course` and `Enrollment`, editable forms with the right widgets per field, and a delete action — all without writing a single template or form-handling route by hand. Fixing an incorrectly missing completion date, for example, becomes: search by student email, open the enrollment, set `completed_at`, save.

## Common Pitfalls
- Exposing the generated panel without authentication — it's a direct window onto raw model data and is a common target if left open by mistake.
- Leaving sensitive or write-protected fields (password hashes, internal-only flags, computed totals) editable in the generated form just because the generator defaulted to including every column.
- Trying to force genuinely custom workflows (multi-step approval, bulk actions with business logic) into the generated CRUD screens instead of building a small dedicated internal endpoint for that one workflow.
- Letting the admin panel become a silent side channel for changes that should go through the same validation and audit trail as the main application — direct database edits bypass business rules the API would normally enforce.
- Assuming the generated panel is suitable as the customer-facing product UI; it's built for trusted internal operators, not end users.

## Try It Yourself
Add a custom action to `EnrollmentAdmin` (most generators support registering one) that marks an enrollment `refunded = True` and, in the same action, logs a line noting who performed the refund and when — rather than allowing `refunded` to be toggled through the plain edit form with no record of who did it.

## Further Reading
- SQLAdmin official documentation (for SQLAlchemy/SQLModel-based Python apps)
- Django documentation, "The Django Admin Site" (the original, most widely used example of this pattern)
- Flask-Admin documentation, for the same pattern in a Flask-based stack

## Key Takeaways
- Admin-panel generators derive CRUD UI directly from existing models, eliminating a category of hand-built internal tooling.
- They stay in sync with the schema automatically, since the UI is generated, not separately maintained code.
- Restrict or hide fields that shouldn't be directly editable, and register custom actions for workflows that aren't plain CRUD.
- Always put the same authentication and audit expectations on the admin panel that you'd put on any other privileged access path.
