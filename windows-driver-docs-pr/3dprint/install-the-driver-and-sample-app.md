---
title: Install the Driver and Sample App
description: This section provides information on installing the driver and the WSD sample app.
ms.date: 03/17/2023
ms.topic: install-set-up-deploy
ai-usage: ai-assisted
ms.custom: sfi-image-nochange
---

# Install the driver and sample app

This section provides information on installing the driver and the WSD sample app.

## Install the driver on a Windows 8.1 machine

To install the print driver in the 3D printing SDK, select the driver's .inf file, open its shortcut menu, and then select **Install**.

## Install the sample app

Start by installing Microsoft Visual Studio 2013 (Professional or Ultimate) and applying any required service packs or updates.

The sample implementation consists of a Microsoft Internet Information Services (IIS) web service implemented in ASP.NET with a http handler that responds to the WS-Print protocol requests.

Directed discovery can operate with the web service running as it works off the http protocol without UDP discovery.

### Installation requirements

Deployment of the web service on a windows machine requires that the machine have IIS and ASP.NET installed along with Microsoft .NET 4.5.

### Install IIS

1. To install IIS, press the **Windows** + **R** key combination to bring up a **Run** dialog box, then type `appwiz.cpl` and press **Enter**.

    :::image type="content" source="images/wsd-app-1.png" alt-text="Screenshot of the Run dialog with appwiz.cpl entered in the Open box.":::

    This will open Control Panel **Programs and Features**.

1. On the **Control Panel Home** pane, select **Turn Windows features on or off**.

    :::image type="content" source="images/wsd-app-2.png" alt-text="Screenshot of Programs and Features with Turn Windows features on or off highlighted.":::

1. In the **Windows Features** dialog, select the **Internet Information Services** check box.

    :::image type="content" source="images/wsd-app-3.png" alt-text="Screenshot of Windows Features with Internet Information Services selected.":::

1. Expand the **Internet Information Services** check box and expand **World Wide Web Services**.

    :::image type="content" source="images/wsd-app-4.png" alt-text="Screenshot of Windows Features with IIS management and World Wide Web Services expanded.":::

1. Expand **Application Development Features**, and then select **.NET Extensibility 3.5**, **.NET Extensibility 4.5**, **ASP.NET 3.5**, **ASP.NET 4.5**, **ISAPI Extensions**, and **ISAPI Filters**.

    :::image type="content" source="images/wsd-app-5.png" alt-text="Screenshot of Windows Features with the required Application Development Features selected.":::

1. Select **OK**. The **Applying changes** dialog shows the progress of the installation.

    :::image type="content" source="images/wsd-app-6.png" alt-text="Screenshot of Windows Features showing the Applying changes progress.":::

1. When the **Applying changes** dialog closes, open a browser and navigate to `https://localhost`.

    :::image type="content" source="images/wsd-app-7.png" alt-text="Screenshot of Internet Explorer showing the IIS default page at localhost.":::

### Publish the project

Publish the Handler project to localhost to deploy the web service.

:::image type="content" source="images/wsd-app-8.png" alt-text="Screenshot of the Visual Studio Publish Web Connection tab configured for Web Deploy to localhost and Default Web Site.":::

Once publishing is successful, browsing to `https://localhost` will result in an empty file being sent back. If the handler is not setup correctly, you will receive an error message or potentially see the default IIS web page.

You can switch the **DefaultAppPool** to run with the **NetworkService** identity and it will continue to work as expected. **DefaultAppPool** should also work across the network as well.

### Verify site bindings

if you need to support IPv6, ensure that the ASP.NET site bindings are created for IPv6.

The Handler project publishes the project to **Default Web Site**.

By default, the site is bound to port 80 on all IP addresses.

:::image type="content" source="images/wsd-app-9.png" alt-text="Screenshot of Site Bindings showing an HTTP binding on port 80 for all IP addresses.":::

### Update Windows Firewall

By default, Windows blocks port 80 on a machine, so you will need to update Windows Firewall to allow World Wide Web Services (http) traffic inbound. Without turning this on, incoming http requests from clients will fail.

:::image type="content" source="images/wsd-app-10.png" alt-text="Screenshot of Windows Firewall allowing World Wide Web Services HTTP on the domain network.":::

### Install the Fabrikam Printer

#### Directed Discovery via Http endpoint

1. Open **Devices and Printers** in **Control Panel**.

1. Select **Add a printer**.

1. Select **The printer I want isn't listed**.

    :::image type="content" source="images/wsd-app-11.png" alt-text="Screenshot of Add Printer with The printer I want isn't listed highlighted.":::

1. Select **Add a printer using TCP/IP address or hostname**.

    :::image type="content" source="images/wsd-app-12.png" alt-text="Screenshot of Add Printer with Add a printer using TCP/IP address or hostname selected.":::

1. Select **Web Services Device** from **Device type** list.

    :::image type="content" source="images/wsd-app-13.png" alt-text="Screenshot of Add Printer with Web Services Device selected in the Device type list.":::

1. Enter a hostname or IP address and select **Next**.

    The **Contacting printer...** progress bar will appear.

    :::image type="content" source="images/wsd-app-14.png" alt-text="Screenshot of Add Printer showing progress while contacting the Web Services Device.":::

    When the Fabrikam printer is installed the following message will display:

    :::image type="content" source="images/wsd-app-15.png" alt-text="Screenshot of Add Printer confirming successful installation of Fabrikam 3D Printer.":::

#### Ad-Hoc Discovery via UDP Multicast

Ad-hoc discovery can be performed by implementing a UDP server that listens to discovery events on port 3702.

For more information on the exchange sequence, see [Discovery and Metadata Exchange Message Patterns](/windows/desktop/WsdApi/discovery-and-metadata-exchange-message-patterns).
