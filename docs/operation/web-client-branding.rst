Web Client branding
===================

You can customize the Web Client for an HTTP or HTTPS file transfer service with your organization's logos, favicon, and stylesheet.
The third-generation Web Client also supports separate color palettes for its light and dark themes.
Each service can use its own theme directory.


Configuring the theme directory
-------------------------------

Set the service's `theme_path` option to the absolute path of a local directory containing the theme files.
For example::

    [services/9ac4-1054-f0e4]
    name = HTTPS File Transfer Service
    type = https
    ui_version = ui-gen-3
    theme_path = C:\File-Server\Theme

Leave `theme_path` empty to use the default SFTPPlus theme.
With a custom theme, the third-generation login heading uses the service name instead of the translated `Web Client` text.
The name is captured when the service starts.
See :doc:`/configuration-server/http-service` for the configuration reference.

Include the following files in the directory:

* `main.css`: your custom stylesheet.
  Leave this file empty if you only want to replace the images.
* `logo.svg`: the logo for the second-generation Web Client and the light theme of the third-generation Web Client.
* `logo-dark.svg`: the logo for the dark theme of the third-generation Web Client.
* `favicon.ico`: the browser icon.

Provide both logo files for the third-generation Web Client.
You can use the same image in both files if it is suitable for both themes.

SFTPPlus loads `main.css` after its bundled stylesheets.
The declarations in this file can override the default color variables without rebuilding the Web Client.


Light and dark color palettes
-----------------------------

The color variables below apply to the third-generation Web Client, selected with `ui_version = ui-gen-3`.
Only override CSS variables whose names start with `--swc-`.
These are the only CSS variables for which SFTPPlus provides a stable customization API.

Define light-theme values under `:root` and dark-theme values under `:root.dark` in `main.css`.
The Web Client adds the `dark` class to the root HTML element when the dark theme is active.
Use `:root.dark` for dark overrides so their selector has the same specificity as the bundled dark-theme declarations.

For example, this `main.css` customizes the page background, text, panels, and interactive accents for both themes:

..  code-block:: css

    :root {
        --swc-background: #f5f3ff;
        --swc-foreground: #312e81;
        --swc-card: #ffffff;
        --swc-primary: #6d28d9;
        --swc-primary-background: #6d28d9;
        --swc-primary-background-hover: #5b21b6;
        --swc-primary-foreground: #ffffff;
        --swc-add-background-start: #6d28d9;
        --swc-add-background-end: #4338ca;
    }

    :root.dark {
        --swc-background: #1e1b4b;
        --swc-foreground: #f5f3ff;
        --swc-card: #312e81;
        --swc-primary: #c4b5fd;
        --swc-primary-background: #6d28d9;
        --swc-primary-background-hover: #5b21b6;
        --swc-primary-foreground: #ffffff;
        --swc-add-background-start: #6d28d9;
        --swc-add-background-end: #4338ca;
    }

Use valid CSS color values, such as hexadecimal colors, `rgb()`, or `oklch()`.
Colors with transparency are also supported, for example `rgb(30 27 75 / 30%)` for a shadow.


Color variable reference
------------------------

These variables control the shared colors described below.
They do not replace every color in the interface;
elements with their own colors, such as provider logos, retain those colors.

The primary accent and primary button background have separate variables so links and focus indicators can remain legible against the page while button text remains legible against the button.

..  list-table:: Page, panel, form, and interaction colors
    :header-rows: 1
    :widths: 35 65

    * - Variable
      - Purpose
    * - `--swc-background`
      - Page background, including the color beneath the login and password recovery background image.
    * - `--swc-foreground`
      - Default text color, form text, and the border of a hovered login form input.
    * - `--swc-card`
      - Background of login, recovery, and password-change panels, the Add folder dialog and folder-created notification, the file browser content area, table header, side menu, top menu, account menu and service information dialog, file action menus, and selected-items toolbar, upload panels and menus, floating form labels, password recovery inputs, the login language selector, Add folder controls, and the theme switcher.
    * - `--swc-card-shadow`
      - Shadow color for login and recovery panels, the Add button, and the selected-items toolbar, the Add folder dialog and its confirmation notification, and the account menu and service information dialog.
        Also used for the service information dialog backdrop.
    * - `--swc-border`
      - Panel separators and borders, including form inputs, OpenID Connect login buttons, upload panels, menus, Add folder controls, the login language selector, and the theme switcher.
    * - `--swc-muted`
      - Secondary text and icons, including form labels, password requirements, and upload details.
    * - `--swc-hover`
      - Hover background for OpenID Connect login buttons and upload controls and menus, account menu buttons, plus the upload progress track.
        Also used at full opacity for hovered selected rows and active side menu pages.
        Hovered unselected rows and action confirmation rows use 70% opacity.
        Selected rows use 30% opacity when not hovered.
        Hovered inactive side menu pages use 40% opacity.
    * - `--swc-primary`
      - Interactive accent for form focus indicators, login and recovery links, folder and download icons, selection borders, upload controls, and upload progress.
    * - `--swc-icon-accent`
      - Accent color for newly created folder indicators and folder icons in the upload history.
    * - `--swc-primary-background`
      - Background of primary buttons, the active theme icon, and checked or partially checked selection controls.
    * - `--swc-primary-background-hover`
      - Background of primary buttons while hovered.
    * - `--swc-primary-foreground`
      - Text and icon color on primary buttons, the Add button, the active theme icon, and selection checkmarks.
    * - `--swc-add-background-start`
      - Starting color of the Add button's background gradient.
    * - `--swc-add-background-end`
      - Ending color of the Add button's background gradient.

..  list-table:: Status colors
    :header-rows: 1
    :widths: 35 65

    * - Variable
      - Purpose
    * - `--swc-success-background`
      - Background of the successful password change message.
    * - `--swc-success-border`
      - Border of the successful password change message.
    * - `--swc-success-foreground`
      - Text of successful password changes, met password requirements, and the sufficient password strength indicator.
    * - `--swc-error-background`
      - Background of error messages.
    * - `--swc-error-border`
      - Border of error messages.
    * - `--swc-error-foreground`
      - Text of the upload panel's error message and failed upload status, plus invalid form input borders, focus indicators, and labels.


Other appearance customizations
-------------------------------

You can add CSS rules to `main.css` to customize elements beyond the documented color variables.

..  attention::
    Customization using HTML elements, CSS classes, and `data-theme` attributes remains a `feature preview`.
    These selectors and the HTML structure can change in future releases.
    This preview limitation does not apply to the documented third-generation color variable names.

The second- and third-generation login pages provide these `data-theme` attributes:

* `data-theme="login-username-prompt"`: username label and input.
* `data-theme="login-password-prompt"`: password label and input.
* `data-theme="login-mfa-input"`: MFA/TOTP code label and input, when the service supports TOTP authentication.
* `data-theme="login-username-password"`: username and password authentication button.

You can hide these elements with CSS in either generation.
Hiding an input does not change the service's authentication requirements.

The `.btn.btn-outlined` selector below applies only to the second-generation Web Client, selected with `ui_version = ui-gen-2`.
For example, the following rules make outlined buttons rounder and hide the MFA input in the second-generation login form:

..  code-block:: css

    .btn.btn-outlined {
        border-radius: 1.125rem;
    }

    [data-theme="login-mfa-input"] {
        display: none;
    }

The second-generation login page also provides these `data-theme` attributes:

* `data-theme="login-no-cookies"`: authentication link for browsers without cookies enabled.
* `data-theme="login-oidc"`: OpenID Connect login label and button.
* `data-theme="login-oidc-alternative"`: explanation of the alternative OpenID Connect login method.
* `data-theme="login-footnotes-button"`: link that opens the service information dialog.
* `data-theme="login-footnotes-dialog"`: service information dialog.

With a custom theme, the second-generation Web Client uses the HTTP/HTTPS service name as the page name on the login and file browser pages.
See :doc:`/operation/http` for the `login_footnotes` service information and custom trigger button configuration.

Contact us if the existing markup prevents a required appearance customization.
