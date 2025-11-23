# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This repository stores n8n workflow automation templates as JSON files. n8n is an open-source workflow automation tool that connects various services and APIs through visual workflows.

## Repository Structure

```
n8n-workflows/
├── workflows/           # Main workflow JSON files
│   ├── ai/             # AI and LLM-related workflows
│   ├── data/           # Data processing workflows
│   ├── integrations/   # Third-party service integrations
│   ├── utilities/      # General utility workflows
│   └── custom/         # Custom/experimental workflows
├── credentials/        # Credential templates (sanitized)
├── docs/              # Workflow documentation
├── scripts/           # Utility scripts for workflow management
└── examples/          # Example workflows for learning
```

## n8n Workflow Management

### Exporting Workflows from n8n

Workflows are exported as JSON files from the n8n UI:
- Click the three dots (⋮) in the top-right corner
- Select "Download" to export as JSON
- Or copy all nodes (Ctrl+C) and paste the JSON directly

### Importing Workflows to n8n

To import workflows into n8n:
```bash
# 1. Copy the workflow JSON file
# 2. In n8n UI, click "Add workflow" or use the import option
# 3. Paste the JSON content or upload the file
```

### Workflow JSON Format

n8n workflows are stored as JSON with this structure:
- `name`: Workflow name
- `nodes`: Array of node configurations
- `connections`: Node relationships and data flow
- `settings`: Workflow-level settings
- `staticData`: Persistent workflow data
- `tags`: Workflow categorization

**Important Security Note**: Exported workflows may contain credential IDs and names. Always sanitize these before committing to version control.

## Common Development Commands

### Version Control
```bash
# Stage workflow changes
git add workflows/

# Commit with descriptive message
git commit -m "Add: [Category] - [Workflow Name] - [Brief Description]"

# Example commit message
git commit -m "Add: AI - OpenAI Chat Completion with RAG - Implements retrieval augmented generation"
```

### Workflow Organization

When adding new workflows:
1. Place JSON file in appropriate category folder under `workflows/`
2. Use descriptive filenames: `category-workflow-name.json`
3. Create corresponding documentation in `docs/` with the same name
4. Remove all credential data before committing

Example filename: `ai-openai-chat-rag.json`

## Naming Conventions

### Workflow Files
- Use lowercase with hyphens
- Format: `[category]-[integration]-[function].json`
- Examples:
  - `data-csv-to-json-converter.json`
  - `integrations-slack-daily-report.json`
  - `ai-openai-text-summarizer.json`

### Workflow Names (in JSON)
- Use Title Case for display names
- Be descriptive and specific
- Include version if maintaining multiple versions
- Example: "Slack Daily Report - v2.0"

### Documentation
- Match workflow filename: `ai-openai-chat-rag.md`
- Include setup instructions, prerequisites, and configuration details

## Workflow Design Best Practices

### Modular Design
- Break complex workflows into sub-workflows using "Execute Workflow" nodes
- Create reusable components for common tasks
- Keep individual workflows focused on single responsibilities

### Error Handling
- Always implement error workflows with "Error Trigger" nodes
- Add "Stop and Error" nodes for controlled failure scenarios
- Use "IF" nodes to validate data before processing
- Log errors to external systems for monitoring

### Performance
- Use "SplitInBatches" node for large datasets
- Implement pagination for API requests
- Add "Wait" nodes to respect rate limits
- Cache frequently accessed data when possible

### Documentation in Workflows
- Use "Sticky Note" nodes to document complex logic
- Add descriptions to all nodes explaining their purpose
- Document expected input/output formats
- Note any external dependencies or prerequisites

## Testing Workflows

Before committing workflows:
1. Test with sample data in n8n
2. Verify error handling with invalid inputs
3. Check credential placeholders are removed
4. Validate all external integrations work as expected
5. Document any required environment variables or settings

## Credentials Management

**Never commit actual credentials to this repository.**

### Credential Template Format
Store sanitized credential templates in `credentials/` with structure:
```json
{
  "name": "credential-name",
  "type": "credentialType",
  "data": {
    "field1": "PLACEHOLDER_VALUE",
    "field2": "PLACEHOLDER_VALUE"
  }
}
```

### Required Credentials Documentation
In workflow documentation, list all required credentials:
- Credential type (OAuth2, API Key, Basic Auth, etc.)
- Service/integration name
- Required scopes or permissions
- Setup instructions or links to official docs

## Sub-Workflows and Reusability

### Creating Sub-Workflows
1. Extract common logic into separate workflow files
2. Store in `workflows/utilities/` or appropriate category
3. Call using "Execute Workflow" node
4. Document input/output parameters clearly

### Sharing Data Between Workflows
- Use "Set" node to prepare data for sub-workflows
- Return structured data from sub-workflows
- Document expected data schemas in workflow notes

## Version Control Strategy

### Branch Strategy
- `main`: Production-ready workflows
- `develop`: Development and testing
- Feature branches: `feature/workflow-name` for new workflows
- Bugfix branches: `fix/workflow-name-issue` for corrections

### Commit Message Format
```
[Action]: [Category] - [Workflow Name] - [Description]

Actions: Add, Update, Fix, Remove, Refactor
Categories: AI, Data, Integrations, Utilities, Custom

Examples:
Add: AI - Claude Code Assistant - Implements AI coding assistant
Update: Data - CSV Parser - Add error handling for malformed rows
Fix: Integrations - Slack Notifier - Correct webhook URL format
```

## Integration-Specific Notes

### AI/LLM Workflows
- Always implement token counting and cost tracking
- Add fallback options for API failures
- Cache responses when appropriate
- Document prompt templates clearly

### Data Processing
- Validate data schema at workflow start
- Implement data transformation logging
- Use "Merge" nodes carefully (document merge strategy)
- Add data validation at each critical step

### API Integrations
- Implement retry logic with exponential backoff
- Respect rate limits (document them in workflow)
- Handle pagination properly
- Log all API errors with context

### Webhook Workflows
- Validate webhook signatures when available
- Document expected webhook payload format
- Implement IP allowlisting if security-critical
- Return appropriate HTTP status codes

## Common Node Patterns

### Data Transformation
- "Code" node for complex JavaScript/Python transformations
- "Set" node for simple field mapping
- "Function" node for reusable JavaScript functions

### Flow Control
- "IF" node for conditional branching
- "Switch" node for multi-way branching
- "Merge" node for combining data streams
- "SplitInBatches" for processing large datasets

### External Communication
- "HTTP Request" for API calls
- "Webhook" for receiving HTTP requests
- "Execute Workflow" for sub-workflow calls

## Troubleshooting Common Issues

### Import Failures
- Verify JSON is valid (use JSON validator)
- Check for credential references that don't exist
- Ensure node types are available in your n8n version
- Remove any custom node dependencies not installed

### Execution Errors
- Check node connections are properly configured
- Validate input data matches expected format
- Verify credentials are configured correctly
- Check for rate limiting or API quota issues

### Performance Issues
- Break large workflows into smaller sub-workflows
- Use batching for processing many items
- Implement caching for repeated operations
- Check for infinite loops in workflow logic

## Contributing Guidelines

When adding new workflows:
1. Test thoroughly in n8n before exporting
2. Remove all credentials and sensitive data
3. Add comprehensive documentation
4. Follow naming conventions
5. Include example data or test cases
6. Update this CLAUDE.md if introducing new patterns

## Additional Resources

- n8n Documentation: https://docs.n8n.io
- n8n Community Forum: https://community.n8n.io
- n8n Workflow Templates: https://n8n.io/workflows
- Export/Import Guide: https://docs.n8n.io/workflows/export-import/
