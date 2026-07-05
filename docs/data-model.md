# ODD Data Model

> This document defines the common vocabulary shared by every canonical object within the Open Device Description (ODD) project.

The purpose of this document is not to define schemas, but to establish a consistent engineering language.

---

# Design Principles

## Truth

Only record information that can be supported by documentation, standards or verified engineering observation.

Unknown values are preferable to incorrect values.

Never invent information to improve completeness.

---

## Canonical Objects

Each engineering concept should exist once.

Objects should reference one another rather than duplicate information.

---

## Relationships

ODD models relationships rather than documents.

Objects should describe themselves and reference other canonical objects where appropriate.

---

## Extensibility

Schemas should tolerate additional optional fields without requiring changes to the core model.

YAML naturally supports this philosophy.

---

# Common Object Structure

Every canonical object should broadly follow the same structure.

```yaml
id:

name:

description:

aliases:

relationships:

implementation:

notes:

references:
```

Not every object will require every field.

Fields should only be included where they provide useful engineering information.

---

# Field Definitions

## `id`

### Purpose

Provides a permanent, machine-readable identifier for the object.

### Rules

- Required.
- Must be globally unique within the ontology.
- Uses lowercase kebab-case.
- Must never change once published.

### Notes

The `id` is how every other object references this object.

Changing an identifier should be considered a breaking change.

### Example

```yaml
id: hdmi
```

---

## `name`

### Purpose

Provides the preferred human-readable name.

### Rules

- Required.
- Should use the commonly accepted engineering name.
- Avoid marketing terminology.

### Example

```yaml
name: High-Definition Multimedia Interface
```

---

## `description`

### Purpose

Provides a concise engineering description.

### Rules

- Optional.
- Describe **what** the object is.
- Avoid implementation-specific details.

### Good Example

```yaml
description: >
  A family of compact electrical connectors designed to carry digital
  audiovisual signals between compatible devices.
```

---

## `aliases`

### Purpose

Records alternative names used by manufacturers or industry.

### Rules

- Optional.
- Does not replace the canonical name.
- Improves searching and interoperability.

### Example

```yaml
aliases:
  - HDMI
```

---

## `relationships`

### Purpose

Defines explicit relationships between canonical objects.

This is one of the most important concepts within ODD.

Rather than copying information between files, objects reference one another.

### Relationship Object

Every relationship should follow the same structure.

```yaml
relationships:
  - type: supports

    target: cec

  - type: carries

    target: hdmi
```

### Fields

| Field    | Purpose                     |
| -------- | --------------------------- |
| `type`   | Nature of the relationship  |
| `target` | Canonical object identifier |
| `notes`  | Optional explanation        |

### Notes

Relationships should describe engineering facts rather than implementation details.

---

## `implementation`

### Purpose

Records implementation-specific behaviour.

### Notes

This field is expected primarily on device objects.

Canonical objects should avoid implementation-specific behaviour wherever practical.

Implementation details may override canonical behaviour where required to accurately represent real hardware.

### Example

```yaml
implementation:
  webcam_output: true

  supported_codecs:
    - h264
```

---

## `notes`

### Purpose

Captures engineering information that cannot reasonably be represented using structured fields.

### Rules

- Optional.
- Factual.
- Should complement structured data rather than duplicate it.

### Example

```yaml
notes:
  - Rear USB-C connector enumerates as a USB webcam.
```

---

## `references`

### Purpose

Records the source of engineering information.

### Notes

References improve traceability and future validation.

Typical references include:

- Manufacturer documentation
- Standards
- Technical manuals
- Developer documentation

### Example

```yaml
references:
  - https://...
```

---

# General Guidance

## Relationships Over Duplication

Whenever possible, reference another canonical object instead of copying information.

---

## Devices Describe Implementations

Devices describe how technologies are implemented.

They should not redefine the technologies themselves.

---

## Canonical Objects Describe Technologies

Canonical objects describe the engineering concept.

They should avoid manufacturer-specific behaviour.

---

## Overrides Are Valid

Devices may override canonical behaviour where required.

Engineering truth always takes precedence over assumptions.

---

## Unknown Is Acceptable

Never invent information.

An omitted field is preferable to an incorrect value.

---

## Validation

Validation should verify structure and consistency.

Validation should never reject valid engineering implementations simply because they are unusual.

---

# Future Evolution

The ODD data model is expected to evolve over time.

Potential future additions include:

- Provenance
- Confidence levels
- Verification status
- Lifecycle metadata
- Internationalisation

These should extend the model rather than fundamentally change it.
