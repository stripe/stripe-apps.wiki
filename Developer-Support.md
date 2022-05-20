# Getting Started
**I’m developing a Stripe App and I need some support.  Where can I go?** \
Many developer questions can be answered in our [Stripe Apps docs](https://stripe.com/docs/stripe-apps) or our Github [wiki](https://github.com/stripe/stripe-apps/wiki).  Be sure to review both the open and closed [Github issues](https://github.com/stripe/stripe-apps/issues) to see if other developers have had the same question.  We also staff a [Discord channel](https://discord.com/channels/841573134531821608/974592073229549638) to provide quick resolutions to specific integration issues.


# FAQs
**What technologies are used in Stripe Apps?** \
Stripe Apps leverage React and Typescript.  While many features of React are supported (e.g. hooks, state, etc.) not all React features are available.  You can read about this in greater detail [here](https://github.com/stripe/stripe-apps/wiki/Getting-Started-with-Stripe-App-Development#stripe-apps-are-and-are-not-react-apps)

**What are the technical limitations of Stripe Apps UI?** \
Stripe Apps do not allow access to the Document Object Model (DOM) and do not support native HTML tags.  Instead developers need to use the [UI Components](https://stripe.com/docs/stripe-apps/ui-toolkit/components) provided by Stripe.

**Can Stripe Apps be monetized?**\
Monetization (charging fees for installation/use) is not currently supported but this feature is on the development roadmap.

**I have an existing Connect Extension application.  Do I need to migrate to Stripe Apps?** \ 
Not right away.  Connect Extensions will have a 2 year grace period during which developers can slowly build out and test their new Stripe App.  

**What are the benefits of migrating a Connect Extension to a Stripe App?** \
Stripe Apps have a more simplified authentication process that will reduce the friction for both developers and users.   Stripe Apps also has a more granular permissions framework for both [objects](https://stripe.com/docs/security/permissions) and [events](https://stripe.com/docs/stripe-apps/reference/event-permissions#event).  This ensures your app is only accessing or modifying the data it needs.