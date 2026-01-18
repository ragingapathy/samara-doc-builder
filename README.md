# Samara Doc Builder v1.8.0

An enhanced document export action for [Open WebUI](https://github.com/open-webui/open-webui) that transforms chat transcripts into professional, print-ready documents with custom branding and formatting.

## Features

- **Toggleable Samara Seal**: Optional minimalist SVG shield/seal that appears on exported documents
- **Custom Civic Header**: Configurable header text for district/government/organization branding
- **UTF-8 Encoding**: Proper character encoding prevents text mangling in exports
- **Professional Formatting**: Clean, print-ready HTML with A4 page sizing
- **Auto-Print Dialog**: Opens print dialog automatically for easy PDF saving
- **Timestamp Metadata**: Automatic date stamping on all exports
- **Safe Syntax**: Properly quoted to prevent syntax errors

## Installation

1. Copy the contents of `samara_doc_builder.json`
2. In Open WebUI, go to **Settings** → **Actions**
3. Click **Import Action**
4. Paste the JSON content
5. Save and enable the action

## Configuration

The action includes two configurable valves:

### `civic_header` (string)
- **Default**: Empty
- **Description**: District/Government Header text
- **Example**: "SAMARA DISTRICT COUNCIL" or "Ministry of Documentation"

### `enable_seal` (boolean)
- **Default**: `false`
- **Description**: Show/hide the Samara Council Seal
- **Note**: Set to `true` to display the shield emblem in the top-right corner

## Usage

1. Have a conversation in Open WebUI
2. Click the **Actions** button
3. Select **Samara Doc Builder**
4. A print dialog will open automatically
5. Save as PDF or print directly

## Output Format

The exported document includes:

- **Header**: Optional civic header and Samara seal
- **Title**: Chat topic (cleaned and formatted)
- **Date**: Export timestamp
- **Content**: Full conversation transcript with USER/SAMARA role labels
- **Styling**: Professional typography with blue accents

## Technical Details

- **Type**: Open WebUI Action
- **Author**: Samara Project
- **Version**: 1.8.0
- **Dependencies**: None (uses browser built-ins)

## Changelog

### v1.8.0
- Added toggleable Samara Seal valve
- Enforced UTF-8 encoding to fix character mangling
- Safe-quoted all strings to prevent syntax errors
- Improved error handling

## Contributing

This is a community project for Open WebUI users. Feel free to:

- Submit issues for bugs or feature requests
- Fork and create pull requests
- Share your customizations
- Suggest improvements

## License

Open source - free to use and modify for the Open WebUI community.

---

**Made with care for the Open WebUI community** 🛡️
