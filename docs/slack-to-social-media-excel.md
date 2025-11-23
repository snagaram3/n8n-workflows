# Slack to LinkedIn, Instagram & Excel Tracker

## Overview

This n8n workflow automatically posts Slack messages to LinkedIn and Instagram, then logs the posting status to an Excel spreadsheet for tracking and analytics.

## Workflow Features

- ✅ Listens for new messages in specified Slack channels
- ✅ Validates message content before posting
- ✅ Posts to LinkedIn (public visibility)
- ✅ Posts to Instagram (requires media for Instagram Graph API)
- ✅ Logs success/failure status to Excel spreadsheet
- ✅ Tracks post IDs and timestamps
- ✅ Error handling with separate error log sheet
- ✅ Continues on failure (won't stop if one platform fails)

## Prerequisites

### Required Accounts
1. **Slack Workspace** with admin access to create apps
2. **LinkedIn Account** with developer access
3. **Instagram Business Account** (for Instagram Graph API)
4. **Microsoft 365 Account** with Excel Online access

### Required n8n Credentials

#### 1. Slack API Credential
- Type: `slackApi`
- Scopes needed:
  - `channels:history`
  - `channels:read`
  - `chat:write`
- Setup: https://api.slack.com/apps

#### 2. LinkedIn OAuth2 Credential
- Type: `linkedInOAuth2Api`
- Permissions needed:
  - `w_member_social` (for posting)
  - `r_liteprofile` (for profile access)
- Setup: https://www.linkedin.com/developers/apps

#### 3. Instagram Basic Display API Credential
- Type: `instagramBasicDisplayApi`
- **Important**: Instagram Graph API requires media (image/video) for posts
- Text-only posts are not supported by Instagram API
- Alternative: Use Instagram Business Account with Facebook Graph API
- Setup: https://developers.facebook.com/docs/instagram-api

#### 4. Microsoft Excel OAuth2 Credential
- Type: `microsoftExcelOAuth2Api`
- Permissions needed:
  - `Files.ReadWrite.All`
- Setup: https://portal.azure.com

## Excel Spreadsheet Setup

### Main Sheet (Sheet1)
Create a spreadsheet with the following columns:

| Column Name | Description |
|------------|-------------|
| timestamp | ISO timestamp of when the post was made |
| message | Original Slack message content |
| linkedin_status | "Success" or "Failed" |
| linkedin_post_id | LinkedIn post ID (or "N/A" if failed) |
| instagram_status | "Success" or "Failed" |
| instagram_post_id | Instagram post ID (or "N/A" if failed) |
| execution_id | n8n workflow execution ID for tracking |

### Error Sheet (Errors)
Create a second sheet named "Errors" with columns:

| Column Name | Description |
|------------|-------------|
| timestamp | When the error occurred |
| error_message | Error description |
| execution_id | Workflow execution ID |
| node_name | Which node caused the error |

## Installation & Configuration

### Step 1: Import Workflow
1. Open n8n
2. Click "Add workflow" → "Import from File"
3. Select `slack-to-social-media-excel.json`
4. Workflow will be imported with placeholder values

### Step 2: Configure Slack Trigger
1. Click on "Slack Trigger" node
2. Select or create Slack credential
3. Replace `CHANNEL_ID_PLACEHOLDER` with your Slack channel ID
   - To find channel ID: Right-click channel → View channel details → Copy ID
4. The webhook will be automatically created when you activate the workflow

### Step 3: Configure Social Media Credentials
1. **LinkedIn:**
   - Click on "Post to LinkedIn" node
   - Select or create LinkedIn OAuth2 credential
   - Follow OAuth flow to authorize access

2. **Instagram:**
   - Click on "Post to Instagram" node
   - Select or create Instagram credential
   - **Note:** You may need to modify this node to use HTTP Request with Facebook Graph API
   - Instagram requires media (images/videos) for posts

### Step 4: Configure Excel Integration
1. Create or open an Excel file in OneDrive/SharePoint
2. Set up the sheets as described above
3. Get the file ID:
   - Open file in Excel Online
   - File ID is in the URL: `https://[tenant]-my.sharepoint.com/.../[FILE_ID]`
4. In both "Update Excel Sheet" and "Log Error to Excel" nodes:
   - Replace `EXCEL_FILE_ID_PLACEHOLDER` with your file ID
   - Verify sheet names match your Excel file

### Step 5: Test the Workflow
1. Click "Test workflow" in n8n
2. Post a message in the configured Slack channel
3. Verify the workflow executes
4. Check LinkedIn, Instagram, and Excel for results

### Step 6: Activate Workflow
1. Click "Active" toggle in top-right
2. Workflow will now run automatically on new Slack messages

## Workflow Logic

```
Slack Message → Extract Data → Validate
                                  ↓
                    ┌─────────────┴─────────────┐
                    ↓                           ↓
              Post LinkedIn              Post Instagram
                    ↓                           ↓
                    └─────────────┬─────────────┘
                                  ↓
                           Merge Results
                                  ↓
                        Prepare Excel Data
                                  ↓
                         Update Excel Sheet
```

### Error Handling Flow
```
Any Error → Error Trigger → Log Error to Excel (Errors sheet)
```

## Important Notes

### Instagram Limitations
Instagram's Graph API **does not support text-only posts**. You have two options:

1. **Modify the workflow** to attach an image:
   - Add an "HTTP Request" node to generate/fetch an image
   - Use Facebook Graph API instead of Instagram Basic Display
   - Create image with text overlay using image generation service

2. **Remove Instagram posting**:
   - Delete the "Post to Instagram" node
   - Update "Merge Results" node to only merge LinkedIn results

### LinkedIn Post Visibility
The workflow posts to LinkedIn with `PUBLIC` visibility. To change:
- Edit "Post to LinkedIn" node
- Modify `visibility` in `additionalFields`
- Options: `PUBLIC`, `CONNECTIONS`

### Rate Limits
Be aware of API rate limits:
- **LinkedIn**: 100 posts per day per user
- **Instagram**: Varies by account type (typically 25-50 posts/day)
- **Excel**: 300 requests per 5 minutes per user

### Data Privacy
- Ensure compliance with your organization's data policies
- Be cautious about posting internal Slack messages publicly
- Consider adding content filtering or approval steps

## Customization Ideas

### Add Content Filtering
Add an "IF" node after validation to check for:
- Specific keywords or hashtags
- Message length requirements
- User permissions
- Channel restrictions

### Add Approval Step
Insert a "Wait" node with a form:
- Pause workflow execution
- Send approval request via email/Slack
- Resume only after approval

### Add Image Generation
For Instagram compatibility:
- Add "HTTP Request" to image generation API (e.g., Placid, Bannerbear)
- Convert text to image with branded template
- Attach image to Instagram post

### Add Analytics
Extend Excel tracking with:
- Engagement metrics (fetch later via API)
- Sentiment analysis of posts
- Posting frequency tracking
- Performance dashboards

### Schedule Posts Instead of Real-time
Replace Slack Trigger with:
- "Schedule Trigger" for batch processing
- Read from Excel/database of queued posts
- Post at optimal times

## Troubleshooting

### Workflow Not Triggering
1. Check workflow is "Active"
2. Verify Slack webhook URL is registered in Slack app
3. Check channel ID is correct
4. Ensure Slack app has proper permissions

### LinkedIn Post Failing
1. Check OAuth credential is still valid (re-authenticate if needed)
2. Verify message content doesn't violate LinkedIn policies
3. Check message length (max 3,000 characters)
4. Review LinkedIn API rate limits

### Instagram Post Failing
1. Verify you're using Instagram Business Account
2. Check if media (image/video) is attached
3. Text-only posts will fail - add media or remove this step
4. Ensure Facebook/Instagram permissions are granted

### Excel Update Failing
1. Verify file ID is correct
2. Check sheet names match exactly (case-sensitive)
3. Ensure column names in Excel match node configuration
4. Re-authenticate Microsoft credential if expired
5. Check file isn't locked/being edited

### Error Not Being Logged
1. Verify "Error Trigger" node is present
2. Check "Errors" sheet exists in Excel file
3. Ensure error workflow is properly connected
4. Check execution log for error details

## Maintenance

### Regular Tasks
- **Weekly**: Review Excel error log for patterns
- **Monthly**: Check API credential expiration dates
- **Quarterly**: Review and update posting policies
- **As needed**: Update node versions when n8n releases updates

### Monitoring
Track these metrics in Excel:
- Success rate by platform (LinkedIn vs Instagram)
- Average execution time
- Error frequency and types
- Post volume over time

## Support & Resources

- n8n Documentation: https://docs.n8n.io
- Slack API Docs: https://api.slack.com
- LinkedIn API Docs: https://docs.microsoft.com/linkedin
- Instagram API Docs: https://developers.facebook.com/docs/instagram-api
- Microsoft Graph API: https://docs.microsoft.com/graph

## Version History

- **v1.0.0** (2025-11-23): Initial version with Slack trigger, LinkedIn/Instagram posting, and Excel tracking

## License

This workflow is provided as-is for use in your n8n instance. Modify as needed for your use case.
