---
title: Branding customization
---

- TOC
{:toc}

## Color

From the "Customize UI" tab in your documentation settings, you can select a color scheme to apply to it, better reflecting your brand.

A preview allows you to anticipate the readability of the final rendering.

![Light mode color settings](/docs/images/help/light-mode-settings.png)

## Logo and favicon

You can upload your own logo and favicon on Bump.sh to customize your documentation with your brand or project colors.

From the "Customize UI" tab in the documentation settings, you can add your own logo and favicon.

![Favicon upload](/docs/images/help/logo-favicon.png)

To provide the best image quality, it is recommended to adhere to the following dimensions for your logo: 140px*36px. Other dimensions will be adjusted by our renderer.

## Dark mode

By default, we apply filters to make your light mode color and logo blend in dark mode. To ensure brand consistency, you can define a custom logo and color dedicated to dark mode.

![Dark mode settings](/docs/images/help/dark-mode-settings.png)

## Social media image

A social media image, also known as "meta image", typically refers to an image that is used as a preview image when a web page is shared on social media platforms and can be displayed in search engine results.<br>
Social media images help make the links posted on social media platforms more attractive, especially when shared or displayed in posts.

By default, Bump.sh will automatically generate a social media image that can be changed to your own later on.

### Use the automated image generation

In case you don't have a visual you could use, Bump.sh will automatically generate a meta image that will display your documentation name, logo and API type.
First generation of this new social media image may take a bit, but any modification or change will start the generation process.

![Meta image example](/docs/images/help/meta-image-example.png)

> The social media image will be modified each time you change the name or the logo.
{: .info}

### Add your own image

From the "Customize UI" tab in the documentation settings, you can add your own social media image.

It is advisable not to exceed a width of 1200px and to maintain the height between 600px and 700px for better integration on most platforms.

![Meta image upload](/docs/images/help/meta-image.png)

## Advanced customization through CSS variables

Bump.sh offers deeper customization options, offering full control of your branding. It makes your Bump.sh doc portal truly blend in with your platform.

CSS variables go further than the settings above: fonts, text, headings, page background and code blocks. You can edit them from the settings of your documentation or hub.

> If you customize fonts, choose widely available fonts and always end with a generic fallback (`sans-serif`, `serif` or `monospace`): your readers may not have your font installed.
{: .info}

### What the CSS variables change

A documentation customized with these CSS variables in the light theme, and where each of them applies [(see it live)](https://bump.sh/demo/doc/goat-vi):

![Image of a customized documentation, with each group of CSS variables pointing to the part of the page it styles](/docs/images/help/css-variables.png)

```css
--font-family: "Helvetica Neue", Arial, sans-serif;
--heading-font-family: Impact, "Arial Black", sans-serif;
--code-font-family: Menlo, Monaco, "Courier New", monospace;
--doc-soft-color: initial;
--text-color: #3a1d4a;
--title-color: #4a148c;
--page-background-color: #fff1e6;
--page-background: #fff1e6;
--code-background-color: #2a0d3d;
--code-text-color: #ffb36b;
```

- **Headings** use Impact in purple (`--heading-font-family`, `--title-color`).
- **Body text** uses Helvetica Neue in dark purple (`--font-family`, `--text-color`).
- **The page background** turns peach (`--page-background-color`, `--page-background`).
- **Code blocks and examples** get a purple background with orange text (`--code-background-color`, `--code-text-color`, `--code-font-family`).

The links, the active navigation entry and the "Ask AI" button keep the primary color: it comes from the [color scheme](#color) setting.

### Edit the CSS variables from the settings

> Editing CSS variables from the settings is in beta and available on request: [contact us](mailto:hello@bump.sh) to enable it for your organization.
{: .info}

From the "Customize UI" tab in your documentation or hub settings, the "CSS variables" section lists every customizable variable with its current value, one declaration per line. The documentations of a hub use the CSS variables of the hub.

![Image of the CSS variables section of the Customize UI settings](/docs/images/help/css-variables-settings.png)

The "Light" and "Dark" tabs hold the values of each theme. The dark theme starts from your light values: a value changed in the "Light" tab also applies to the dark theme, unless you set another one in the "Dark" tab.

Edit the values you want to change, then click "Preview": your documentation or hub opens in a new tab with these values, before anything is saved. The preview of a documentation needs a deployed version.

Save once you are happy with the result: only the values which differ from the defaults are saved. To go back to a default value, set it back or delete its line.

#### Customizable variables

| Variable | Role |
| --- | --- |
| `--font-family` | the global font family |
| `--heading-font-family` | the font family used for headings (h1, h2, h3, ...) |
| `--code-font-family` | the font family used for code blocks and examples |
| `--doc-soft-color` | the soft tint used for the active navigation entry, labels and chips |
| `--text-color` | the color used for body text |
| `--title-color` | the color used for headings |
| `--page-background-color` | the page background color |
| `--page-background` | the full page background. Also accepts a gradient |
| `--code-background-color` | the background color of code blocks and examples, dark in both themes |
| `--code-text-color` | the text color of code blocks and examples, dark in both themes |

The primary color (`--doc-base-color`) is set with the [color scheme](#color) setting.

By default, `--doc-soft-color` is set to `initial`: it is then derived from the primary color. Set it back to `initial` or delete its line to derive it again.

#### Accepted values

A value accepts any CSS a variable can hold: colors (`#1c64f2`, `rgb(28 100 242)`), font lists (`"Roboto", sans-serif`), gradients (`linear-gradient(#fff1e6, #ffffff)`), other variables (`var(--title-color)`), and the `!important` flag.

> A value can't contain `;`, `{`, `}`, `<` or `>`, nor leave a string or a comment unclosed. When a line declares an unknown variable or an invalid value, an error is displayed and nothing is saved.
{: .info}

### Customize through your own CSS

These CSS variables cover most branding needs. If your design requires more, such as hiding the "Powered by Bump.sh" logo or applying your own borders, custom CSS is available with our [custom plans](https://bump.sh/pricing/).

> [Contact us](mailto:hello@bump.sh) to discuss your needs: we'll help you set it up.
{: .success}

## Hub customization

All of these customization settings can be applied to all the documentation within a [hub](/help/hubs/).

These options are available directly in the "Customize UI" tab in the hub settings.
