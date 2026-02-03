---
description: "Guidelines for maintaining consistency and quality in this wiki"
applyTo: "**/*.md"
---

# Wiki Maintenance Instructions

These instructions define the standards for maintaining consistency and quality in the ADO_az-devops-agents-k8s wiki. Follow them when creating or updating any wiki page.

## Official Source of Truth

The official repository is the authoritative source for all documentation:

- Repository: <https://github.com/cad4devops/ADO_az-devops-agents-k8s>
- Reference repository code, scripts, and configurations when documenting features
- Keep wiki content synchronized with repository changes
- Link to repository files when referencing specific code or configuration examples

## Screenshots and Images

Screenshots enhance documentation but require proper context and accessibility.

### Alt Text Requirements

Every image must include descriptive alt text that:

- Describes what the image shows, not just its purpose
- Provides enough context for readers using screen readers
- Avoids generic phrases like "screenshot" or "image of"
- Includes relevant UI element names and states

Example of proper alt text:

```markdown
<img alt="Import repository dialog in Azure DevOps with GitHub URL entered in the clone URL field" src="..." />
```

### Screenshot Context

Each screenshot should be accompanied by:

- A brief description above the image explaining what it demonstrates
- Use the format: `> **Screenshot:** Description of what the image shows`
- Ensure the screenshot captures only the relevant portion of the screen
- Avoid including sensitive information (tokens, passwords, personal data)

Example:

```markdown
> **Screenshot:** Azure DevOps service connection configuration showing the subscription dropdown

<img alt="Service connection dialog with Azure subscription selection dropdown expanded" src="..." />
```

### Image Hosting

- Host images using GitHub's asset hosting (user-attachments)
- Use descriptive filenames when possible
- Ensure images are appropriately sized for readability

## Step Numbering

Maintain clean, sequential step numbering throughout documentation.

### Numbering Rules

- Use whole integers only (1, 2, 3, not 1.1, 6.5, or 3a)
- When adding steps between existing ones, renumber all subsequent steps
- Sub-steps within a numbered step should use bullet points or lettered lists
- Each major section with steps should restart numbering at 1

### When to Renumber

Renumber steps when:

- Inserting a new step between existing steps
- Removing a step from the sequence
- Reorganizing step order

Example of proper sub-step formatting:

```markdown
## Step 3: Configure the Environment

1. Open the configuration file
2. Update the required settings:
   - Set the `AZP_URL` value
   - Set the `AZP_TOKEN` value
   - Set the `AZP_POOL` value
3. Save and close the file
```

### Section Numbering

- Use "Step X:" prefix for major procedural sections in the Table of Contents
- Keep step numbers aligned between the TOC and section headings
- Update both locations when renumbering

## Content Structure

### Table of Contents

- Maintain an accurate Table of Contents at the top of long documents
- Use anchor links that match section headings exactly
- Update the TOC when adding, removing, or renaming sections

### Code Blocks

- Specify the language for syntax highlighting
- Use `powershell`, `bash`, `yaml`, or `text` as appropriate
- Include comments for complex commands
- Test commands before documenting them

### Callouts and Notes

Use blockquotes for important information:

```markdown
> **Note:** Important information the reader should know

> **Warning:** Critical information about potential issues

> **Tip:** Helpful suggestion for better outcomes
```

## Validation Checklist

Before submitting wiki updates, verify:

- [ ] All images have descriptive alt text
- [ ] Screenshots include context descriptions
- [ ] Step numbers are sequential integers (no decimals)
- [ ] TOC matches section headings
- [ ] Code blocks specify the correct language
- [ ] Links to repository are accurate and functional
- [ ] Content aligns with current repository state
