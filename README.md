# Enterprise Integration Hub (EIH)

**An ABAP Cloud-based enterprise integration platform for API orchestration, data transformation, monitoring, and external system connectivity.**

![Status](https://img.shields.io/badge/Status-Planning%20%26%20Analysis-orange)
![Platform](https://img.shields.io/badge/Platform-SAP%20BTP-blue)
![Language](https://img.shields.io/badge/Language-ABAP-blue)

## Project Status

**Planning & Technical Analysis — Development Not Started**

The project is currently in the planning and technical analysis phase. Architecture, requirements, data modeling, technology stack, and development environment are being defined before implementation.

## Overview

Enterprise Integration Hub (EIH) is a project designed to centralize and standardize communication between external systems and REST APIs within the SAP ecosystem.

The platform aims to provide reusable integration components for HTTP communication, JSON processing, data validation, transformation, execution tracking, logging, and error management.

## Architecture

The project follows a layered architecture inspired by Clean Architecture and Object-Oriented Programming principles.

| Layer | Responsibility |
|---|---|
| Presentation | OData, RAP, and future Fiori interface |
| Application | Use cases and integration orchestration |
| Domain | Business rules, entities, and contracts |
| Infrastructure | HTTP clients, JSON processing, and adapters |
| Persistence | Data storage and repository implementations |

## Technology Stack

- **ABAP Cloud**
- **SAP BTP ABAP Environment**
- **ABAP Objects (OOP)**
- **SAP HANA**
- **Open SQL**
- **CDS**
- **RAP and OData**
- **SAP Fiori** (planned)

## Development Environment

- [SAP BTP Cockpit](https://cockpit.btp.cloud.sap/)
- [SAP BTP Trial](https://account.hanatrial.ondemand.com/)
- [SAP Learning](https://learning.sap.com/)
- [ABAP Development Tools (ADT)](https://tools.hana.ondemand.com/#abap)
- [SAP ABAP Environment Documentation](https://help.sap.com/docs/sap-btp-abap-environment)

*Note: SAP BTP ABAP Environment availability depends on the current Trial offering, region, and account entitlements.*

## Initial Proof of Concept

The first integration will use the [ViaCEP API](https://viacep.com.br/) to validate HTTP communication, JSON processing, data mapping, and response handling.

## Roadmap

| Version | Milestone |
|---|---|
| 0.1 | ABAP Cloud environment setup |
| 0.2 | HTTP communication |
| 0.3 | JSON processing |
| 0.4 | Integration Engine |
| 0.5 | API Registry |
| 0.6 | Persistence and execution history |
| 0.7 | Error management and retry |
| 0.8 | RAP and OData services |
| 0.9 | Monitoring dashboard |
| 1.0 | Initial stable release |

## Project Goals

- Apply object-oriented development principles.
- Build reusable integration components.
- Explore ABAP Cloud and SAP BTP.
- Implement REST API integrations.
- Develop structured logging and error handling.
- Apply software architecture and data modeling concepts.

## License

Intended to be released under the MIT License.

---

**Enterprise Integration Hub (EIH)**  
*Connecting systems through structured and reusable integrations.*
