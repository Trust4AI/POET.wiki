# API Overview

The POET API is designed to provide a simple and efficient interface for generating template-based prompts, managing templates and their placeholders. The API follows REST principles and uses JSON for requests and responses, facilitating integration into a wide variety of applications and services.

## Key Features    
* Prompt Generation: Utilizes customizable templates to generate varied and specific prompts.
* Placeholder Management: Facilitates the creation and manipulation of placeholders used in templates.
* Interactive Documentation: Includes interactive documentation through Swagger and ReDoc to facilitate API exploration and usage.

## Main Endpoints

The POET API is organized into several key endpoints, each serving a specific function:

* Templates
    * Get All Templates: GET /api/v1/templates
    * Get Template by ID: GET /api/v1/templates/{template_id}
    * Download Templates in CSV: GET /api/v1/templates/download

* Placeholders
    * Get All Placeholders: GET /api/v1/placeholders
    * Get Placeholders by Template ID: GET /api/v1/placeholders/template/{template_id}
    * Get Placeholder by ID: GET /api/v1/placeholders/{placeholder_id}

* Inputs
    * Generate Inputs: GET /api/v1/input/generate
    * Generate Inputs with Template: POST /api/v1/input/generateWithTemplate
    * Generate Inputs with Template ID: GET /api/v1/input/generateWithTemplateId