POET is a template-based prompt generator for testing large language models (LLMs). It leverages customizable JSON
templates to create diverse prompts, enabling comprehensive evaluation across various scenarios and inputs.
This tool is complementary to [EVA](https://github.com/Trust4AI/EVA), a tool for classifying text inputs.
Integration options include a Docker image launching a REST API with interactive documentation, facilitating its use
and integration. POET is part of the [Trust4AI](https://trust4ai.github.io/trust4ai/) research project.

# Table of contents
1. [Home](https://github.com/Trust4AI/POET/wiki)
1. [User Guide](https://github.com/Trust4AI/POET/wiki/User-Guide)
    1. [API Overview](https://github.com/Trust4AI/POET/wiki/User-Guide#api-overview)
        1. [Key Features](https://github.com/Trust4AI/POET/wiki/User-Guide#key-features)
        1. [Main Endpoints](https://github.com/Trust4AI/POET/wiki/User-Guide#main-endpoints)
    1. [Example of use](https://github.com/Trust4AI/POET/wiki/User-Guide#examples-of-use)
        1. [Example 1: Generate a list of sentences](https://github.com/Trust4AI/POET/wiki/User-Guide#example-1-generate-a-list-of-sentences)
        1. [Example 2: Download templates](https://github.com/Trust4AI/POET/wiki/User-Guide#example-2-download-templates)
1. [API Endpoints](https://github.com/Trust4AI/POET/wiki/API-Enpoints)
    1. [Get All Templates](https://github.com/Trust4AI/POET/wiki/API-Enpoints#get-all-templates)
    1. [Download Templates CSV](https://github.com/Trust4AI/POET/wiki/API-Enpoints#download-templates-csv)
    1. [Get Template by ID](https://github.com/Trust4AI/POET/wiki/API-Enpoints#get-template-by-id)
    1. [Get All Placeholders](https://github.com/Trust4AI/POET/wiki/API-Enpoints#get-all-placeholders)
    1. [Get Placeholders by Template ID](https://github.com/Trust4AI/POET/wiki/API-Enpoints#get-placeholders-by-template-id)
    1. [Get Placeholder by ID](https://github.com/Trust4AI/POET/wiki/API-Enpoints#get-placeholder-by-id)
    1. [Generate Inputs](https://github.com/Trust4AI/POET/wiki/API-Enpoints#generate-inputs)
    1. [Generate Inputs with Template](https://github.com/Trust4AI/POET/wiki/API-Enpoints#generate-inputs-with-template)
    1. [Generate Inputs with Template ID](https://github.com/Trust4AI/POET/wiki/API-Enpoints#generate-inputs-with-template-id)