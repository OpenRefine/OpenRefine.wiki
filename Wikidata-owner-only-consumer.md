For official introduction of owner-only consumers, see https://www.mediawiki.org/wiki/OAuth/Owner-only_consumers.

> Owner-only consumers are a method to use OAuth for authentication and permission control while avoiding most of the complexity of the OAuth protocol (which is in the grant authorization process). 

Here are the steps to register an owner-only consumer and use it in the OpenRefine Wikidata or Wikimedia Commons extension.

1. Visit https://meta.wikimedia.org/wiki/Special:OAuthConsumerRegistration/propose. You need to login to Wikidata or Wikimedia Commons first to use that page. 
1. Set  "Application name" to any name you like, such as "Foo's owner-only consumer".
1. Set "Consumer version" to "1.0".
1. Set the "OAuth protocol version" to "OAuth 1.0a".
1. Set the "Application description" to any description you like, for example, you can still set it to "Foo's owner-only consumer".
1. **DO** check "This consumer is for use only by Foo".
1. Set "Applicable project" to "www.wikidata.org" (you can type "wikidatawiki" to find it quickly in the drop-down list).
1. Check "Request authorization for specific permissions".
1. For Applicable grants, check "High-volume editing", "Edit existing pages" and "Create, edit, and move pages".
1. Read the agreement which begins "By submitting this application,..." and click the checkbox next to it to agree to the terms
1. Click the "Propose consumer" button at the bottom of the page

The final register form should look like this:

<p align="center">
<img src="https://user-images.githubusercontent.com/29347603/84726979-abda1800-afc0-11ea-8c5f-6fcc69ea9141.png" alt="register-owner-only-consumer" width="350" height="1080" />
</p>

After submitting, you will get your owner-only consumer.

<p align="center">
<img src="https://user-images.githubusercontent.com/29347603/84473740-2acb0a00-acbc-11ea-8125-3fa5ccff6b91.png" alt="register-owner-only-consumer-result" wdith="350" height="250" />
</p>

Write the credentials down in some safe place for future reference.

That's it, go and try your owner-only consumer in the Wikidata extension login dialog!