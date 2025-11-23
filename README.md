# n8n Workflows Repository

A collection of automated workflow templates for [n8n](https://n8n.io), the open-source workflow automation platform. This repository contains production-ready workflows for social media automation, data processing, integrations, and more.

## 📋 Table of Contents

- [About](#about)
- [Quick Start](#quick-start)
- [Repository Structure](#repository-structure)
- [Available Workflows](#available-workflows)
- [How to Use](#how-to-use)
- [Contributing](#contributing)
- [Resources](#resources)
- [License](#license)

## 🎯 About

This repository serves as a centralized library of n8n workflow automations. All workflows are:
- ✅ Exported as JSON files for easy import
- ✅ Fully documented with setup instructions
- ✅ Version controlled with Git
- ✅ Organized by category and use case
- ✅ Sanitized (no credentials included)

## 🚀 Quick Start

### Prerequisites

1. **n8n instance** - Running locally or on a server
   - [Self-hosted installation](https://docs.n8n.io/hosting/)
   - [n8n Cloud](https://n8n.io/cloud/)
   - [Docker](https://hub.docker.com/r/n8nio/n8n)

2. **Git** - For cloning this repository

3. **Required credentials** - Varies by workflow (see individual documentation)

### Installation

```bash
# Clone this repository
git clone git@github.com:snagaram3/n8n-workflows.git

# Navigate to the directory
cd n8n-workflows

# Browse available workflows
ls workflows/
```

### Import a Workflow

1. **Option A: Direct Import**
   ```bash
   # Open the workflow JSON file
   cat workflows/integrations/slack-to-social-media-excel.json

   # Copy the contents
   # In n8n UI: Click "+" → "Import from File" → Paste JSON
   ```

2. **Option B: Download from GitHub**
   - Navigate to the workflow file on GitHub
   - Click "Raw" button
   - Save the file locally
   - In n8n: Import from File → Select downloaded JSON

3. **Option C: Use n8n Import URL** (if available)
   ```
   https://raw.githubusercontent.com/snagaram3/n8n-workflows/main/workflows/[category]/[workflow-name].json
   ```

## 📁 Repository Structure

```
n8n-workflows/
├── README.md                    # This file
├── CLAUDE.md                    # AI assistant guidance
├── workflows/                   # Workflow JSON files
│   ├── ai/                     # AI and LLM workflows
│   ├── data/                   # Data processing workflows
│   ├── integrations/           # Third-party integrations
│   ├── utilities/              # Utility workflows
│   └── custom/                 # Custom/experimental workflows
├── credentials/                # Credential templates (sanitized)
├── docs/                       # Detailed documentation
│   └── [workflow-name].md      # Per-workflow documentation
├── scripts/                    # Utility scripts
└── examples/                   # Example workflows for learning
```

## 📦 Available Workflows

### Integrations

#### Slack to LinkedIn, Instagram & Excel Tracker
**File:** `workflows/integrations/slack-to-social-media-excel.json`
**Documentation:** [docs/slack-to-social-media-excel.md](docs/slack-to-social-media-excel.md)

Automatically posts Slack messages to LinkedIn and Instagram, then logs the posting status to an Excel spreadsheet.

**Features:**
- Listens for Slack messages in specified channels
- Posts to LinkedIn with public visibility
- Posts to Instagram (requires image attachment)
- Tracks success/failure in Excel spreadsheet
- Error logging to separate Excel sheet
- Continues on failure (resilient)

**Required Services:**
- Slack
- LinkedIn
- Instagram (Business Account)
- Microsoft Excel Online

---

*More workflows coming soon! Check back regularly or [contribute](#contributing) your own.*

## 🔧 How to Use

### Step 1: Import Workflow

Choose one of the import methods from [Quick Start](#quick-start).

### Step 2: Configure Credentials

Each workflow requires specific credentials. Check the workflow's documentation for:
- Required credential types
- Necessary permissions/scopes
- Setup instructions

**Example:**
```
Required Credentials:
✓ Slack API (OAuth2)
✓ LinkedIn OAuth2
✓ Microsoft Excel OAuth2
```

### Step 3: Update Placeholders

After importing, update these common placeholders:
- `CHANNEL_ID_PLACEHOLDER` → Your actual channel ID
- `EXCEL_FILE_ID_PLACEHOLDER` → Your Excel file ID
- `CREDENTIAL_ID` → Select your configured credential

**Find placeholders:**
- Check node configurations
- Look for `PLACEHOLDER` in field values
- Review sticky notes in the workflow

### Step 4: Test the Workflow

1. Click **"Test workflow"** button
2. Trigger the workflow manually or via its trigger event
3. Check execution log for errors
4. Verify expected outputs

### Step 5: Activate

1. Click the **"Active"** toggle in the top-right
2. Workflow will now run automatically based on its trigger
3. Monitor executions in the **"Executions"** tab

## 🛠️ Workflow Best Practices

### Before Importing
- Read the full documentation in `docs/`
- Ensure you have all required credentials
- Understand rate limits and quotas
- Review security and privacy considerations

### After Importing
- Test thoroughly with sample data
- Configure error handling appropriately
- Set up monitoring/alerting if needed
- Document any customizations you make

### Security
- **Never commit credentials** to this repository
- Use environment variables for sensitive data
- Review credential permissions (principle of least privilege)
- Sanitize workflow exports before sharing

## 🤝 Contributing

We welcome contributions! Here's how to add your workflows:

### Adding a New Workflow

1. **Export from n8n**
   - Open your workflow in n8n
   - Click "⋮" → "Download"
   - Save as `[category]-[name].json`

2. **Sanitize the workflow**
   - Remove all credential values
   - Replace sensitive data with `PLACEHOLDER` values
   - Remove any private/proprietary information

3. **Organize files**
   ```bash
   # Place workflow in appropriate category
   workflows/[category]/[workflow-name].json

   # Create documentation
   docs/[workflow-name].md
   ```

4. **Create documentation**

   Use this template:
   ```markdown
   # Workflow Name

   ## Overview
   Brief description

   ## Prerequisites
   - Required services
   - Credentials needed

   ## Setup Instructions
   Step-by-step guide

   ## Configuration
   Placeholders to update

   ## Troubleshooting
   Common issues
   ```

5. **Follow naming conventions**
   - Files: `category-integration-function.json`
   - Lowercase with hyphens
   - Descriptive and specific

6. **Commit and push**
   ```bash
   git add workflows/ docs/
   git commit -m "Add: [Category] - [Workflow Name] - [Brief Description]"
   git push origin main
   ```

### Contribution Guidelines

- ✅ Test workflows before submitting
- ✅ Remove all credentials and sensitive data
- ✅ Provide comprehensive documentation
- ✅ Follow naming conventions
- ✅ Include example data/use cases
- ✅ Add error handling
- ✅ Update this README if adding new categories

## 📚 Resources

### n8n Documentation
- [Official Documentation](https://docs.n8n.io)
- [Workflow Templates](https://n8n.io/workflows)
- [Node Reference](https://docs.n8n.io/integrations/)
- [Community Forum](https://community.n8n.io)

### Learning Resources
- [n8n Courses](https://docs.n8n.io/courses/)
- [Video Tutorials](https://www.youtube.com/@n8n-io)
- [Blog & Guides](https://blog.n8n.io)

### API Documentation
- [Slack API](https://api.slack.com/docs)
- [LinkedIn API](https://docs.microsoft.com/linkedin/)
- [Instagram Graph API](https://developers.facebook.com/docs/instagram-api)
- [Microsoft Graph API](https://docs.microsoft.com/graph/)

### Related Projects
- [n8n GitHub](https://github.com/n8n-io/n8n)
- [Community Nodes](https://www.npmjs.com/search?q=n8n-nodes-)
- [Awesome n8n](https://github.com/n8n-io/awesome-n8n) (if exists)

## 📖 Additional Documentation

- **[CLAUDE.md](CLAUDE.md)** - Guidance for Claude Code AI assistant
  - Repository structure and conventions
  - Development best practices
  - Workflow design patterns
  - Version control strategies

## 🐛 Troubleshooting

### Common Issues

**Workflow Import Fails**
- Verify JSON is valid (use online JSON validator)
- Check n8n version compatibility
- Ensure all referenced nodes are available

**Credentials Not Working**
- Re-authenticate OAuth connections
- Verify API scopes/permissions
- Check credential expiration dates

**Execution Errors**
- Review execution logs in n8n
- Check for rate limiting
- Verify input data format
- Ensure external services are accessible

**Need Help?**
- Check workflow documentation in `docs/`
- Search [n8n Community Forum](https://community.n8n.io)
- Review [n8n Documentation](https://docs.n8n.io)
- Open an issue in this repository

## 📄 License

This repository is provided as-is for use with n8n. Individual workflows may have specific requirements or limitations based on the APIs and services they integrate with.

**Usage:**
- ✅ Use workflows in your n8n instance
- ✅ Modify and customize for your needs
- ✅ Share with others (ensure credentials are removed)
- ⚠️ Respect rate limits and terms of service of integrated APIs
- ⚠️ Ensure compliance with data privacy regulations

## 🌟 Star This Repo

If you find these workflows helpful, please star this repository to show your support!

## 📬 Contact

For questions, suggestions, or contributions, please:
- Open an issue on GitHub
- Submit a pull request
- Join the [n8n Community](https://community.n8n.io)

---

**Built with ❤️ using [n8n](https://n8n.io) - Fair-code licensed workflow automation**

**Assisted by [Claude Code](https://claude.com/claude-code) - AI-powered coding assistant**
