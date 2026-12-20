# Code0 Usage Example 1

## Task

Understand the purpose of models.py.

## Prompt

Explain the purpose of models.py and identify its important classes and methods with actual source references.

## Result

The inspection of `src/requests/models.py` identified three important classes:

- `Request` (lines 284–355): Represents an HTTP request.
- `PreparedRequest` (lines 378–454): Represents a fully prepared request ready to be sent.
- `Response` (lines 732–1184): Represents the server response.

Important methods include:

- `Request.prepare()` (lines 360–375)
- `PreparedRequest.prepare()` (lines 424–451)
- `PreparedRequest.prepare_body()` (lines 576–652)
- `Response.iter_content()` (lines 907–978)
- `Response.json()` (lines 1091–1125)
- `Response.raise_for_status()` (lines 1144–1170)

## Use

This helped me understand how requests, prepared requests and responses are represented in the project.