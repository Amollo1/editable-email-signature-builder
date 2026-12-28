# Editable Email Signature Builder

A responsive, browser-based tool for creating professional email signatures with editable contact information, a profile photo or company logo, and clickable professional links.

## Application Preview

![Editable Email Signature Builder](screenshots/application-preview.png)

Built with **HTML5, CSS3, and vanilla JavaScript**, the application runs entirely in the browser and does not require a framework, backend, database, or build process.

## Generated Email Signature Preview

![Generated Email Signature](screenshots/generated-signature-preview.png)

<p align="center">
  <strong>Created by <a href="https://github.com/Amollo1">Benard Onyango Omoga</a></strong><br>
  <a href="https://amollo1.github.io/">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/benard-omoga-870b77145/">LinkedIn</a> ·
  <a href="https://github.com/Amollo1">GitHub</a>
</p>

---

## Overview

The Editable Email Signature Builder helps individuals create a clean, consistent email signature without manually writing HTML. Users can enter their details, add a photo or company logo, preview the result as they work, and copy or export the generated signature.

The interface includes a personal branding header with links to GitHub, a portfolio website, and LinkedIn. The generated email signature uses a compact, table-based layout with inline styles to improve compatibility with common email clients.

## Features

- **Live preview:** The signature updates as the form fields are edited.
- **Editable contact details:** Add a full name, professional title, organisation, email address, phone number, and location.
- **Professional profile links:** Add or update GitHub, portfolio, and LinkedIn URLs. These appear as clickable buttons in the generated signature.
- **Photo or company logo:** Use an image URL or upload an image from your device.
- **Image customisation:** Choose a circular or square image and select a display size.
- **Copy formatted signature:** Copy rich HTML for pasting into an email client's signature editor.
- **Download signature:** Export the generated signature as a standalone HTML file.
- **View and copy HTML:** Inspect the generated markup and copy the source code.
- **Responsive interface:** The builder adapts to desktop, tablet, and mobile screen sizes.
- **No dependencies:** Uses browser-native HTML, CSS, and JavaScript without external libraries or frameworks.

## Preview

The application presents two main work areas:

1. **Personalise your signature** — enter contact details, profile URLs, and image settings.
2. **Preview and export** — review the live signature, copy the formatted output, download it, or inspect its HTML.

To add screenshots to this README, create a `screenshots/` folder and save images such as `builder-interface.png` and `signature-preview.png`. You can then embed them here using standard Markdown image syntax.

## Technology Stack

| Technology | Use |
|---|---|
| HTML5 | Application structure and form controls |
| CSS3 | Layout, responsive styling, colours, and visual presentation |
| Vanilla JavaScript | Form handling, live preview, validation, copying, and export |
| FileReader API | Reading a locally selected image for preview and signature generation |
| Clipboard API | Copying the formatted signature and HTML source |
| Blob and URL APIs | Creating downloadable HTML files |

## Getting Started

### Requirements

- A modern web browser such as Google Chrome, Microsoft Edge, Firefox, or Safari.
- No installation, package manager, server, or build tools are required for local use.

### Run locally

1. Clone or download this repository.

   ```bash
   git clone https://github.com/Amollo1/editable-email-signature-builder.git
   ```

2. Open the project folder.

   ```bash
   cd editable-email-signature-builder
   ```

3. Open `index.html` in your browser.

You can also download the HTML file and open it directly. The application is a static, client-side project.

## How to Use

1. Open the application in your browser.
2. Edit the name, professional title, organisation (optional), email address, phone number, and location.
3. Review or change the GitHub, portfolio, and LinkedIn URLs.
4. Add a profile photo or company logo using an image URL or the file upload control.
5. Choose the image shape and size.
6. Review the live signature preview.
7. Select **Copy formatted signature** to copy the rich signature, or **Download HTML file** to save it as an HTML document.
8. Paste the copied signature into the signature settings of your email provider and send a test email to check its appearance.

### Adding the signature to Gmail

1. Open Gmail in a desktop browser.
2. Select **Settings** (the gear icon), then **See all settings**.
3. Under the **General** tab, find the **Signature** section.
4. Create or select a signature.
5. Paste the copied formatted signature into the signature editor.
6. Choose the signature defaults for new emails and, if desired, replies and forwards.
7. Save the settings and send a test message to verify the layout and links.

Email clients can handle pasted HTML and images differently. Always test the signature in the email service and devices you use.

## Image and Email-Client Notes

- **HTTPS image URLs are recommended.** A publicly accessible HTTPS image URL is generally more reliable for email signatures than an image embedded directly in the HTML.
- **Local uploads are embedded in the generated markup.** The application reads a selected image in the browser and embeds it as a data URL. This is convenient, but it can make the copied HTML significantly larger.
- **Keep uploaded images small.** The current upload control accepts image files up to 2 MB. A large embedded image may cause an email provider to reject the signature because of its signature-size limit.
- **Some email clients block remote images.** Recipients may need to allow images to be displayed. Some clients may also alter spacing, fonts, or button appearance.
- **Test before relying on it.** Send a test email to another account and check the signature on desktop and mobile.

For Gmail, if an uploaded image causes a signature-size error, use a smaller image, provide a publicly accessible HTTPS image URL, or insert the image directly through Gmail's signature editor.

## Project Structure

The repository can remain simple because the application is self-contained:

```text
editable-email-signature-builder/
│
├── index.html       # Complete application (HTML, CSS, and JavaScript)
├── README.md        # Project documentation
├── LICENSE          # Optional: add a licence if you choose to publish one
└── screenshots/     # Optional: application and generated-signature screenshots
```

The `LICENSE` file and `screenshots/` folder are optional and should only be included once you have added them.

## Deploy with GitHub Pages

GitHub Pages can host this static application directly from the repository.

1. Ensure the main application file is named `index.html` and is in the repository's root directory.
2. Push the project to a GitHub repository.
3. Open the repository on GitHub and select **Settings**.
4. Open **Pages** from the repository settings menu.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select the `main` branch and the `/ (root)` folder, then save.
7. After GitHub Pages finishes publishing, open the URL shown in the Pages settings and test the application.

For a repository named `editable-email-signature-builder` under the `Amollo1` account, the expected project URL is:

`https://amollo1.github.io/editable-email-signature-builder/`

The URL becomes active after GitHub Pages is configured and the deployment succeeds.

Official documentation: [GitHub Pages Quickstart](https://docs.github.com/en/pages/quickstart).

## Privacy and Security

- The application does not include a backend, database, analytics service, or account system.
- Form values and locally selected images are processed in the user's browser; this project does not submit them to an application server.
- An image supplied through a URL is requested by the browser and may also be requested by email clients when the signature is displayed.
- Avoid publishing real private contact details or personal photographs in screenshots, sample data, or source-control commits.
- Use profile and image URLs that you trust. The generated signature includes links that recipients can open.

## Limitations

- Rendering can vary between Gmail, Outlook, Apple Mail, and other email clients.
- The builder cannot guarantee that every email client will preserve all colours, spacing, fonts, image shapes, or button styles.
- Embedded image data increases the size of the generated signature.
- The application does not save form entries between browser sessions. Download the generated signature if you need to keep a copy.
- A live website image URL must be publicly accessible to recipients for it to display reliably.

## Contributing

Suggestions, bug reports, and improvements are welcome. To propose a change:

1. Fork the repository.
2. Create a feature branch.
3. Make and test your changes in a modern browser.
4. Submit a pull request describing the improvement.

For changes that affect email output, test the generated signature in more than one email client where possible.

## Roadmap Ideas

Potential future improvements include:

- Additional signature themes and colour presets.
- More profile and social-link options.
- Better image compression before embedding.
- Optional character or HTML-size guidance for email-provider limits.
- Saved signature presets through an opt-in local storage feature.
- Additional tested layouts for different email clients.

## Author

**Benard Onyango Omoga**  
Data Analyst | Business Intelligence Developer  
Nairobi, Kenya

- GitHub: [@Amollo1](https://github.com/Amollo1)
- Portfolio: [amollo1.github.io](https://amollo1.github.io/)
- LinkedIn: [Benard Onyango Omoga](https://www.linkedin.com/in/benard-omoga-870b77145/)

## Licence

No licence is included with this project by default. If you intend to make the source code reusable by others, add a licence file and ensure that its terms match the permissions you want to grant. Until a licence is added, the project remains subject to the default copyright rules.
