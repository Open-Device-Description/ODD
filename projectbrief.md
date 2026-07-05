# Open Device Description (ODD)

> **An open, structured documentation standard for Professional AV and Broadcast equipment.**

---

# Vision

Open Device Description (ODD) is an open-source project that defines a common, structured way to describe Professional AV and Broadcast equipment.

The project bridges the gap between traditional manufacturer documentation and modern software tooling by creating a canonical, machine-readable representation of devices that can also generate high-quality human documentation.

Rather than replacing manufacturer documentation, ODD complements it by extracting and organising technical information into a reusable format.

The same source data should be capable of producing:

- Human-readable documentation
- Static documentation websites
- AI-ready context
- JSON and API outputs
- Integration metadata
- Search indexes
- Validation reports

ODD aims to become the common description layer for broadcast and professional AV equipment.

---

# Project Goals

The project has four primary goals.

## 1. Standardised Documentation

Provide a consistent structure for documenting broadcast and AV equipment regardless of manufacturer.

Documentation should clearly describe:

- Device purpose
- Physical characteristics
- Connectors
- Capabilities
- Supported media formats
- Control interfaces
- APIs
- Supported protocols
- Operational notes
- Firmware considerations
- Known limitations
- References to official manufacturer documentation

---

## 2. Machine Readability

All information should be represented in a structured format that software can understand without relying on natural language processing.

The canonical source should be structured YAML validated against a published schema.

---

## 3. AI Compatibility

The structured data should allow Large Language Models and software agents to accurately understand a device without reading hundreds of pages of documentation.

AI compatibility is a design objective, not the primary purpose of the project.

---

## 4. Open Ecosystem

ODD should integrate with existing open-source projects rather than competing with them.

Potential consumers include:

- Documentation generators
- Asset management systems
- Monitoring platforms
- Control systems
- Diagramming tools
- AI assistants
- Automation platforms

---

# Design Principles

The project should always be:

- Open Source
- Vendor Neutral
- Human Readable
- Machine Readable
- Extensible
- Version Controlled
- Validated
- Reproducible
- Automation Friendly

---

# Core Philosophy

## Canonical Source

Every piece of technical knowledge should exist in one canonical location.

Generated documentation should never become the source of truth.

---

## Composition Over Duplication

Reusable information should be defined once and referenced by many devices.

Examples include:

- APIs
- Protocols
- Connectors
- Capabilities
- Media formats
- Manufacturers

Device definitions should only contain information unique to that specific device.

---

## Generated Documentation

Human documentation is generated from structured source data.

The documentation generator assembles reusable components into complete documentation.

---

# Repository Structure

The project is organised around reusable knowledge objects.

```
schema/
manufacturers/
devices/
apis/
protocols/
connectors/
capabilities/
formats/
generators/
scripts/
docs/
tests/
```

Each directory represents a canonical object type.

---

# Canonical Objects

## Manufacturer

Describes a manufacturer.

Example:

- Blackmagic Design
- Ross Video
- Sony
- Kiloview

---

## Device

Represents a specific product model.

A device references reusable objects and contains only unique information.

---

## API

Defines a reusable control interface.

Examples:

- Blackmagic Streaming API
- Ross Dashboard API
- Kiloview REST API

API definitions include:

- Authentication
- Transport
- Commands
- Examples
- Limitations
- Documentation references

---

## Protocol

Defines communication protocols.

Examples:

- RTMP
- SRT
- VISCA
- Ember+
- NMOS
- SNMP

Protocols are documented once and referenced by devices.

---

## Connector

Defines physical interfaces.

Examples:

- RJ45
- HDMI Type A
- BNC
- SFP
- XLR-4 Power

---

## Capability

Defines reusable functional capabilities.

Examples:

- Encoder
- Decoder
- Router
- Recording
- Multiview
- Streaming

---

## Format

Defines reusable media formats.

Examples:

- H.264
- H.265
- AAC
- MPEG-TS
- NDI HX
- ST 2110

---

# Outputs

From the canonical source, ODD should be capable of generating:

- Markdown documentation
- Static documentation website
- JSON
- AI context
- Search index
- Validation reports

All generated outputs originate from the same structured source.

---

# Scope

The project focuses on describing devices and their technical characteristics.

The project does **not** attempt to become:

- A control platform
- A monitoring platform
- An inventory system
- A documentation website
- A network management system

Those systems are expected to consume ODD rather than be part of it.

---

# Long-Term Vision

ODD aims to become the equivalent of OpenAPI for Professional AV and Broadcast equipment.

Manufacturers, developers and the open-source community should be able to publish and consume structured device descriptions using a common, vendor-neutral standard.

The project should become a trusted foundation upon which documentation, software, automation and AI systems can be built.