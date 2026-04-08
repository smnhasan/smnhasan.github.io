---
title: "The Template Method Pattern"
parent: "Design Patterns"
grand_parent: "Blog"
nav_order: 7
---

# The Template Method Pattern

## Learning Objectives
- Understand how Template Method fixes the shape of an algorithm while letting subclasses vary individual steps.
- Implement a base class with a non-overridable skeleton method and overridable step methods.
- Distinguish Template Method from Strategy and know when each fits better.

## Why This Matters
Many workflows share the same overall shape but differ in a few specific steps: exporting a document always means "gather data, format it, write it out," but the formatting differs for PDF versus DOCX versus HTML. Without a shared skeleton, each variant reimplements the whole workflow, and the sequencing (validate before formatting, always close resources at the end, and so on) can drift out of sync between variants — a bug fix to the ordering in one export path may never make it into the others. Template Method fixes this by writing the overall algorithm exactly once, in a base class, and exposing only the steps that legitimately differ as methods subclasses override.

## The Pattern
A base class defines one concrete "template" method that lays out the fixed sequence of steps as a series of calls to other methods on `self`. Some of those methods are already implemented in the base class (shared behavior); others are declared abstract, forcing every subclass to supply its own version. Subclasses never override the template method itself — only the individual step methods — so the overall algorithm's shape and ordering stay identical across every variant, while the details of each step vary per subclass.

## Diagram
```mermaid
classDiagram
    class DocumentExporter {
        <<abstract>>
        +export(document) bytes
        #validate(document)
        #format_content(document)* bytes
        #write_footer()* str
    }
    class PdfExporter {
        #format_content(document) bytes
        #write_footer() str
    }
    class HtmlExporter {
        #format_content(document) bytes
        #write_footer() str
    }
    DocumentExporter <|-- PdfExporter
    DocumentExporter <|-- HtmlExporter
    note for DocumentExporter "export() is the template method:\nfixed sequence, not overridden"
```

## Code Example
```python
from abc import ABC, abstractmethod


class DocumentExporter(ABC):
    """Base class defining the fixed export algorithm."""

    def export(self, title: str, body: str) -> bytes:
        # This is the template method — its sequence never changes.
        self._validate(title, body)
        content = self._format_content(title, body)
        footer = self._write_footer()
        return content + footer.encode("utf-8")

    def _validate(self, title: str, body: str) -> None:
        # Shared step: every subclass gets this for free.
        if not title.strip():
            raise ValueError("Document title cannot be empty")

    @abstractmethod
    def _format_content(self, title: str, body: str) -> bytes:
        """Subclasses must define how the main content is formatted."""

    @abstractmethod
    def _write_footer(self) -> str:
        """Subclasses must define their own footer text."""


class PdfExporter(DocumentExporter):
    def _format_content(self, title: str, body: str) -> bytes:
        # Stand-in for real PDF-generation logic.
        return f"%PDF-LIKE\nTITLE: {title}\nBODY: {body}\n".encode("utf-8")

    def _write_footer(self) -> str:
        return "\n[Generated as PDF]"


class HtmlExporter(DocumentExporter):
    def _format_content(self, title: str, body: str) -> bytes:
        return f"<html><h1>{title}</h1><p>{body}</p></html>".encode("utf-8")

    def _write_footer(self) -> str:
        return "\n<!-- Generated as HTML -->"


class PlainTextExporter(DocumentExporter):
    def _format_content(self, title: str, body: str) -> bytes:
        return f"{title}\n{'=' * len(title)}\n{body}\n".encode("utf-8")

    def _write_footer(self) -> str:
        return "\n-- end of document --"


def export_and_show(exporter: DocumentExporter, title: str, body: str) -> None:
    result = exporter.export(title, body)
    print(result.decode("utf-8"))
    print("-" * 30)


if __name__ == "__main__":
    title, body = "Quarterly Report", "Revenue grew 12% year over year."

    export_and_show(PdfExporter(), title, body)
    export_and_show(HtmlExporter(), title, body)
    export_and_show(PlainTextExporter(), title, body)

    # The fixed validation step runs for every subclass, no matter which:
    try:
        export_and_show(HtmlExporter(), "", body)
    except ValueError as e:
        print("Validation caught it:", e)
```

## Common Pitfalls
- Making the template method itself overridable (not marking intent clearly, or not documenting it as fixed) — subclasses may then silently break the shared sequence.
- Exposing too many "hook" methods, so subclasses effectively have to reimplement most of the algorithm anyway, defeating the point of sharing it.
- Confusing this with Strategy: Template Method varies *steps within a fixed algorithm* via inheritance, while Strategy swaps an *entire algorithm* via composition — reach for Strategy when you need to change algorithms at runtime without subclassing.
- Using deep inheritance chains of exporters when composition (injecting a formatter object, à la Strategy) would be more flexible for a system with many independent axes of variation.

## Try It Yourself
Add a `MarkdownExporter` subclass with its own `_format_content` and `_write_footer`. Confirm you never touched `export()` or `_validate()`, and that empty-title validation still correctly rejects a Markdown export.

## Further Reading
- Gamma, Helm, Johnson, Vlissides — *Design Patterns: Elements of Reusable Object-Oriented Software*, Template Method chapter.
- Refactoring.Guru — "Template Method" pattern guide, including its comparison to Strategy.
- Martin Fowler's writing on "Hollywood Principle" ("don't call us, we'll call you"), which underlies how template methods invoke subclass hooks.

## Key Takeaways
- Template Method fixes an algorithm's overall shape in a base class and delegates specific steps to subclasses.
- The template method itself is not overridden; only its step methods are.
- Shared steps live once in the base class, so behavioral fixes apply to every subclass automatically.
- Prefer Strategy over Template Method when the whole algorithm — not just a step — needs to vary at runtime.
