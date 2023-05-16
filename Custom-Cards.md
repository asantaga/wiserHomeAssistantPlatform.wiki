This integration provides 2 custom cards to help you manage your Wiser environment.  Both of these are installed automatically with the integration and will appear in the list of cards when adding in a dashboard.

## Schedule Card

This was a much requested feature due to the poor UI within the Wiser App.  However, Home Assistant does not have any native functionality to be able to manage schedules of this type, so we decided to build our own.  I would like to give a shout out to @neilsfaber who writes the amazing scheduler-card integration and card for HA where we have used his code to learn how to do this, and copied some of his ideas/code.

It is very simple to use/add the card.  If you go to add a card to your dashboard, you will now see the Wiser Schedule Card in the list.  Just add like any other card.

***NOTE:*** If you use YAML mode for your Lovelace Dashboards, you will need to add the resource entry manually as below:

```yaml
    - url: /wiser/wiser-schedule-card.js
      type: module
```

Instead of lots of words about how to use this card, we thought best to do a short video which may lack Tarantino quality directorship but should get the point across!  Link below the images.


![image](https://github.com/asantaga/wiserHomeAssistantPlatform/assets/11211952/1dd0510a-06e2-49d1-a012-579f1071ff15)

[**Link to Overview Video**](https://www.loom.com/share/6c85291deee94d709f36515be8fc1763)

We hope you enjoy it and find it useful in managing your Wiser environment via HA.