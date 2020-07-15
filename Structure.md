The LocalGov Drupal distribution organises content around the **services** that UK councils (Local Government) provide.

This follows the information architecture developed and tested at Brighton & Hove and Croydon councils and documented well by [The Royal Borough of Kensington and Chelsea](https://www.rbkc.gov.uk/rbkc-digital-services/how-website-structured)

The premise is that most visitors to a council website want one piece of information or to do one thing, then leave. Most of the information people want falls under one of the 'service areas' a council provies. 

For example, services might include "Council tax" or "Rubbish, recycling and streets". 

## Services content types

* Services have a **landing page**, _eg: Rubbish and Recycling_. This gives a high level overview, and links to some specific common actions _order a bin_ and other sublanding pages,
* The **sublanding page** a second level of hierarchy, _eg: Garden Waste_. Contains a more specific collection of links to actions for the service: _order a garden waste bin_ and other information _what goes in your garden waste bin_.
* The **pages** contain one specific action or information for the service and can be placed directly in one Landing Page or in one Sublanding page.

The hierarchy is only ever two layers deep. Surfacing information in different ways can be done with **Topics** which are not related to the service, but cross-multiple services. Thus the pages providing an action or information are posted in topics, not services landing pages that present pages for that service.

`@todo link to demosite services section - screenshot`

The pages can additionally be structured with [step-by-step](https://design-system.service.gov.uk/patterns/step-by-step-navigation/), guide and directory navigation. Information or actions can be grouped across services in **topics**.

## Step By Step

Following [the pattern from gov.uk](https://design-system.service.gov.uk/patterns/step-by-step-navigation/) this provides **pages** containing the individual steps or tasks, with an **overview** of the process.

A step-by-step overview can, but does not have to be, placed into a service.
Additionally a step-by-step overview can be added to topics, so it can be found collected with similar content in different services.

## Guide

A guide operates much as a **sublanding page** but offers additional contents and previous-next pagination. It has an **overview** of the contents and description of the guide, and **pages** that contain the individual information or tasks.

A guide overview can, but does not have to be, placed into a service.
Additionally a guide overview can be added to topics, so it can be found collected with similar content in different services. `[@tobeconfirmed](https://github.com/localgovdrupal/localgov_topics/issues/4) As guides contain a specific set of content the topic should cover every page in the guide. So pages are not in topics but the guide itself.`