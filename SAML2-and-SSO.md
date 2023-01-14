# SAML2


SAML2 stands for _Security Assertion Markup Language_ and you can fundamentally think of it as an XML payload sent over HTTP that proves an actor is who they say they are. The user identity data within these assertions are in the form of XML attributes such as email, username, etc and are referred to as claims.

## A few quick definitions


**IdP**: Identity Providers. These are the services that manage and store user credentials, such as Amazon Cognito for those of us who have taken or are taking CCP or Azure Active Directory for the Telescope project.

**SP**: This stands for service provider and is what the actor would like access to, any application or website that you need authorization to access full functionality, to connect to, etc.

**RP**: Relying Party. This refers to any service that is relying on an IdP for user information.

**SSO**: Single Sign On, meaning a user can sign in with one set of credentials across several websites so long as they allow the use of the same IdP. There will be seperate sessions, tokens and cookies for each of the websites but they are all redirected to and trust the same IdP so the same credentials can be used.

**Claims**: XML attributes such as email, username, etc that come from an IdP that claim the user is such and such.

## Putting them together

Generally the way this auth-tango works is that there is going to be a RP that would like to check an actor's credentials, it is in the actor's interest to provide the RP with verification so they can access the SP and the services they are after. The actor will have identity information stored in an IdP, this could be belonging to the same system in which case they would be verified and let through or it could be from another similar system that the RP could redirect to and this is where SSO and SAML come into play. If the actor has their identity information stored in another IdP that the RP trusts they can redirect to that and allow for a SAML assertion to be generated and returned that would be proof of the actors identity along with all the attributes the system would need to classify their clearance, work with select personal information, etc.  

For an example lets say you work in a large company and you have a friend who is working for a partner company that occasionally develops with you on your projects. You both want to access one of your company's applications. When you go to sign into the application it checks the inhouse IdP that the company uses and allows you access since it can find you and your information. Your friend goes to do the same thing but the company's system does not recognize him, he is not a part of their IdP. For the sake of this example your company's system knows to redirect to their partner firm's IdP to allow them to sign in. Once signed in there a SAML assertion will be generated and passed back to the original system to authorize the user and transmit pertinent personal data.

For another real world example you can imagine signing into the Epic Games Launcher to play Fortnite. You could have an Epic Games account and log in straight away or you could not have one and select log-in with Google. Epic Games redirects to a Google log-in form and allows retrieval of your information through Google's IdP, google will pass back a SAML2 assertion with some of your information and you will be allowed to play your games.

In this case...

the Relying Party is Epic's Login system that is gatekeeping you,

the IdP would be Google Sign-in,

the Service Provider is the Launcher that has the games you would like to play,

and there would be a SAML assertion created with the info Epic wants.

David has previously written a [SAML blog](https://blog.humphd.org/not-so-simple-saml/) when first getting it working with Telescope and has some code explanation in here as well.

If you would like another similar practical example he also outlines the SP and IdP in the Telescope case.



