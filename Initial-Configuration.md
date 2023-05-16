## Initial Configuration

Once you have installed the integration and restarted Home Assistant, your hub should be automatically discovered.  In this case, select the configure option from the discovered device.

![image](https://github.com/asantaga/wiserHomeAssistantPlatform/assets/11211952/93767eb3-e7f4-4fd9-8dbc-62e417f7f7f0)


If your hub is not automatically discovered, then select to add a new integration and find Drayton Wiser Integration for Home Assistant

![image](https://github.com/asantaga/wiserHomeAssistantPlatform/assets/11211952/cba142d0-8dfb-4199-ad87-a73ee3ae4dc9)

You will then be presented with the setup screen below

![image](https://github.com/asantaga/wiserHomeAssistantPlatform/assets/11211952/6ba1c7e1-d728-4fdf-8a99-81d4de1c0a47)


In the case of a discovered device, the IP address of your Wiser Hub will be prepopulated.  If adding via Add Integration, you will need to supply this.

You will also need your Wiser Hub's secret key.  Follow the below instructions to obtain this.

### Find your Wiser Hub Secret key

Reference `https://it.knightnet.org.uk/kb/nr-qa/drayton-wiser-heating-control/#controlling-the-system`

1. On your hub, press the setup button and the led should flash green.
2. Use your phone or tablet and connect to the wifi SSID (that you should now see available) that is Wiserxx_xxxxxx
3. Once connected to this wifi network, open your browser and go to `http://192.168.8.1/secret`
4. You can then copy your key to an email to send to another device or copy and paste into the HA config if setting up integration via your phone/tablet.