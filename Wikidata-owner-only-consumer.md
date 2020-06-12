For official introduction of owner-only consumers, see https://www.mediawiki.org/wiki/OAuth/Owner-only_consumers.

> Owner-only consumers are a method to use OAuth for authentication and permission control while avoiding most of the complexity of the OAuth protocol (which is in the grant authorization process). 

Here are the steps to register an owner-only consumer and use it in the OpenRefine Wikidata extension.

1. Visit https://meta.wikimedia.org/wiki/Special:OAuthConsumerRegistration/propose. You need to login to Wikidata first to use that page. 
2. Set  "Application name" to any name you like, such as "Foo's owner-only consumer".
3. Set "Consumer version" to "1.0".
4. Set the "OAuth protocol version" to "OAuth 1.0a".
5. Set the "Application description" to any description you like, for example, you can still set it to "Foo's owner-only consumer".
6. **DO** check "This consumer is for use only by Foo".
7. Set "Applicable project" to "*".
8. Check "Request authorization for specific permissions".
9. For Applicable grants, check "High-volume editing", "Edit existing pages" and "Create, edit, and move pages".
10. Check "By submitting blah blah.." and click "Propose consumer".

The final register form should look like this:

<p align="center">
<img src="https://user-images.githubusercontent.com/29347603/84473723-24d52900-acbc-11ea-9e4a-ed8334fc7040.png" alt="register-owner-only-consumer" width="350" height="1080" />
</p>

After submitting, you will get your owner-only consumer.

<p align="center">
<img src="https://user-images.githubusercontent.com/29347603/84473740-2acb0a00-acbc-11ea-8125-3fa5ccff6b91.png" alt="register-owner-only-consumer-result" wdith="350" height="250" />
</p>

Write the credentials down in some safe place for future reference.

That's it, go and try your owner-only consumer in the Wikidata extension login dialog!