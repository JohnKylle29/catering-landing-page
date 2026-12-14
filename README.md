# Kuya Fher Buffet & Catering

A responsive single-page website for Kuya Fher Buffet & Catering. Visitors can compare restaurant and off-site packages, browse the shared catering menu and food tray prices, see the balloon backdrop add-on, and inquire by phone or Facebook.

[Visit the live website](https://kuyafhercateringandbuffetservices.pages.dev/)

## Run locally

1. Open `KuyaFherCatering.sln` in Visual Studio 2022.
2. Make sure the **ASP.NET and web development** workload, the **.NET Framework 4.8 targeting pack**, and **IIS Express** are installed.
3. Select **IIS Express** and press **F5**. The solution's local URL is `http://localhost:52917/`.

The site also opens directly from `KuyaFherCatering.Web/index.html` in a browser.

## Project layout

| Path | Purpose |
| --- | --- |
| `KuyaFherCatering.sln` | Visual Studio 2022 solution |
| `KuyaFherCatering.Web/index.html` | Page content, navigation, and mobile menu behavior |
| `KuyaFherCatering.Web/styles.css` | Site styles and responsive layouts |
| `KuyaFherCatering.Web/assets/` | Logo assets |
| `KuyaFherCatering.Web/Web.config` | IIS Express default page configuration |

## Deploy to Cloudflare Pages

The public site is served as static files. Prepare an upload folder or ZIP with this structure:

```text
index.html
styles.css
assets/
  kuya-fher-logo-transparent.png
```

In the `kuyafhercateringandbuffetservices` Cloudflare Pages project, create a **Production** deployment and upload the folder or ZIP. After deploying, check the public homepage, both Catering Menu buttons, the Food Trays section, and the mobile menu. [Cloudflare Pages Direct Upload guide](https://developers.cloudflare.com/pages/get-started/direct-upload/)
