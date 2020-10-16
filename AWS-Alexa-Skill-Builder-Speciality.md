This guide covers material for Alexa skill builder speciality certification.  This exam, unlike other, goes too deep into the subject, so you will need to understand all the details around build , test , deploy cycle for skills along with all details of request, response jsons , interfaces and 3rd party integrations. In the links below, wherever you see code examples, do them where feasible. For most part you can get away by just using your phone as a test device. I had access to Alexa Echo, which I used along with phone.
I did not go through publish process, I just went through it and let it fail to understand the process.

## [Build and publish Alexa skill tutorial](https://developer.amazon.com/en-US/alexa/alexa-skills-kit/get-deeper/tutorials-code-samples/build-an-engaging-alexa-skill)

## Skill Development
* [Different Skill Models](https://developer.amazon.com/en-US/docs/alexa/ask-overviews/understanding-the-different-types-of-skills.html)
* [Skill Invocation](https://developer.amazon.com/en-US/docs/alexa/custom-skills/understanding-how-users-invoke-custom-skills.html)
* [Invocation Name Requirement](https://developer.amazon.com/en-US/docs/alexa/custom-skills/choose-the-invocation-name-for-a-custom-skill.html)
>>  * Can be changed anytime during development 
>>  * Cannot be changed once skill is published
* [Build Skill using Console](https://developer.amazon.com/en-US/docs/alexa/devconsole/create-a-skill-and-choose-the-interaction-model.html)
  * This above step walks you through build and test cycle for a skill. At this point just go through the process, most of the things may not make sense and that is fine.
* [Understand Alexa Hosted Skills](https://developer.amazon.com/en-US/docs/alexa/hosted-skills/build-a-skill-end-to-end-using-an-alexa-hosted-skill.html)
* Build Skill Using CLI [Overview](https://developer.amazon.com/en-US/docs/alexa/smapi/quick-start-alexa-skills-kit-command-line-interface.html) and [Create Skill using CLI](https://developer.amazon.com/en-US/docs/alexa/smapi/ask-cli-intro.html) 
  * I used CLI predominantly from this point*  onward. Using CLI gets you detailed access to all the code and build files, so one can understand what exactly goes behind the scenes. Developer console was used to view what all was being created in what section when CLI pushed the code.

## Custom Skill
* [Create Intents, Utterances and Slots](https://developer.amazon.com/en-US/docs/alexa/custom-skills/create-intents-utterances-and-slots.html)
  * At the bottom of above page, there is "json" example, use that to update the code that you generated in development section and see if you can get it to work. My code is here for [reference](https://github.com/skamalj/aws-alexa)
* [Custom Slot Types](https://developer.amazon.com/en-US/docs/alexa/custom-skills/create-and-edit-custom-slot-types.html)
* [Synonyms and IDs](https://developer.amazon.com/en-US/docs/alexa/custom-skills/define-synonyms-and-ids-for-slot-type-values-entity-resolution.html)
* [Collect Multiple Values](https://developer.amazon.com/en-US/docs/alexa/custom-skills/collect-multiple-values-in-a-slot.html)
* ### My Notes
> > * Custom slots – Used for list of items not supported by inbuilt types 
> > * Returned values are not limited to list of values specified in definition.  If NLU engine understands other words as part of the type it will return that.  
> > * Use Validation rules to limit the values if required 
> > * When entering slot values, developer console provides suggestions for other similar values which can be used.  
> > * Slot type name can only include alphabets and underscore 
> > * Slot type values can be bulk uploaded using a csv file. 
> > * Slots have id, name and synonyms 
> > * On match return entity includes, ID, Canonical Value and Value the user spoke. (Understand the response json as to where they are?)  
> > * In-built slots can be extended similar to custom slots.  Any new values added are treated alongside the inbuilt ones.  
> > * Resolutions object is included in response to indicate if the resolution came from inbuilt values or custom values 
> > * Custom slots can be modified at runtime using dynamic entities using Dialog.UpdateDynamicEntities (supports replace and update) 
### Dialog Model
> > Dialog model runs within the scope of one intent. That is to complete the required values for a given intent.  Important pieces are "Required" slots, Slot Elicitation (To ask for slot values), Slot Confirmation (Confirming slot value with user), Intent Confirmation (confirming entire intent with captured values) and finally slot validation rules. Work with code where possible to understand the dialog structure.
* [Elicitation and Confirmation](https://developer.amazon.com/en-US/docs/alexa/custom-skills/define-the-dialog-to-collect-and-confirm-required-information.html)
* [Slot Validation](https://developer.amazon.com/en-US/docs/alexa/custom-skills/validate-slot-values.html)
* ### My Notes
> > * Intent confirmation 
> >   * Know how to define intent confirmation? 
> >   * How do you handle if user changes the input during confirmation ? 
> >     * Check Intent.confirmationStatus, value for this is set to DENIED (else it is CONFIRMED) and DialogState is COMPLETED.  
> > * Dialog Delegate 
> >   * Auto Delegation can be enabled for whole skill or for individual intents 
> >   * In this case intentrequest is sent only when all slots are filled 
> >   * Manage yourself – Use Dialog.Delegate, Dialog.ElicitSlot, ConfirmSlot to fill the slot values. IntentRequest by backend is received after each turn. 
> >   * Dialog.Delegate directive can only be used while DialogState is incomplete. 
> >   * Auto-delegation can be defined for whole skill and then can be manually defined for selective intents. 
> >   * Auto delegation can be enabled in custom->interfaces (on Console)
> >   * In JSON, delegationStrategy is defined in dialog or in intents. Values can be "ALWAYS" or "SKILL_RESPONSE" (turned off for skill)
* ### [Using Built-in Intents](https://developer.amazon.com/en-US/docs/alexa/custom-skills/implement-the-built-in-intents.html)
  * [Standard Intents](https://developer.amazon.com/en-US/docs/alexa/custom-skills/standard-built-in-intents.html) 
  * ### My Notes
> > * Extend the intents: Provide samples to augment the existing functionality, but this is optional and generally there is no need to provide samples 
> > * The structure of the intent is namespace.action<property@entitytype> Ex. AMAZON.SearchAction<object@WeatherForecast> 
> > * Scoping Intents with Properties: More specific intents can be defined by using properties on entity types Action<propertyName@EntityType[propertyName]> 
> > * Example: SearchAction<object@WeatherForecast[temperature] will restrict weather intent to utterances which refer / ask for temperature 
> > * Standard built-in intents cannot use slots 
> > * AMAZON.stopIntent is mandatory for skill certification and should return "shouldEndSession". 
> > * AMAZON.FallbackIntent: This is not triggered when in dialog, unless specific utterances have been specified to match fallback 
> >   * Use Intent history to see what all utterances are going to fallback and use this to refine your model. Intent history is available under "interaction model" in developer console. 
> >   * FallbackIntentSenstivity controls what and how many utterances go to fallback 
> > * Only list type from built-in slot types can be extended for custom values  
### Handle Requests and Response
* [Request Types and Handlers](https://developer.amazon.com/en-US/docs/alexa/custom-skills/handle-requests-sent-by-alexa.html). This page covers different pieces of response which can be sent Ex text, cards, re-prompt etc. understand these.
* [Managing sessions](https://developer.amazon.com/en-US/docs/alexa/custom-skills/manage-skill-session-and-session-attributes.html)
  * [Understand session attributes](https://developer.amazon.com/en-US/docs/alexa/alexa-skills-kit-sdk-for-nodejs/manage-attributes.html)  I used nodejs for practice, hence this example is from node sdk.  If you need links for other sdks then check it on the previous link.
* [Enriching response with cards](https://developer.amazon.com/en-US/docs/alexa/custom-skills/include-a-card-in-your-skills-response.html)
> > * Simple – Text title and content 
> > * Standard – Text Title and Content + small and largeimage urls 
> > * Supports JPEG and PNG 
> > * Image endpoints must be SSL enabled and have CORS enabled. 
> > * LinkAccount – Used for account linking 
> > * AskForPermissionConsent – Ask for user permissions 
> > * On screen devices, card is only displayed if APL or display template is not provided 
* [Using SSML in responses](https://developer.amazon.com/en-US/docs/alexa/custom-skills/speech-synthesis-markup-language-ssml-reference.html). Just a hint on how deep the exam goes, every tag in this one is potential question. 
* [Handling delayed/long responses](https://developer.amazon.com/en-US/docs/alexa/custom-skills/send-the-user-a-progressive-response.html)
### [Provide personalized responces](https://developer.amazon.com/en-US/docs/alexa/custom-skills/add-personalization-to-your-skill.html)
> > * Users should have voice profile activated, so that user can be recognized. 
> > * Privacy policy is must for skills using personalization 
> > * Profile API will return details of account holder not the details of user identified by Alexa. 
> > * Alexa requests include personId( details of person speaking) and userid( user object of alexa account). Skill can use person object to personalize the skill response. 
> > * Without account linking accesstokens are not present in the requests 
> > * [Personalization and Account linking](https://developer.amazon.com/en-US/docs/alexa/custom-skills/personalization-and-account-linking.html). Understand the relation between two and how they operate together.
### Testing the Skill
* [Test and debug using console](https://developer.amazon.com/en-US/docs/alexa/devconsole/test-your-skill.html)
* [Identify Utterance Conflict](https://developer.amazon.com/en-US/docs/alexa/custom-skills/find-utterance-conflicts-in-your-model.html)
* [Test using Utterance Profiler](https://developer.amazon.com/en-US/docs/alexa/custom-skills/test-utterances-and-improve-your-interaction-model.html)
* [Model batch testing](https://developer.amazon.com/en-US/docs/alexa/custom-skills/batch-test-your-nlu-model.html)
* [Using Alexa App for Testing](https://developer.amazon.com/en-US/docs/alexa/custom-skills/test-and-debug-a-custom-skill.html)
* [Beta Testing](https://developer.amazon.com/en-US/docs/alexa/custom-skills/skills-beta-testing-for-alexa-skills.html)
  * Points to note is how users are onboarded for beta testing? what happens when duration expire? at what stage can beta testing be started?
* [Intent History](https://developer.amazon.com/en-US/docs/alexa/custom-skills/review-intent-history-devconsole.html)
* [Testing a webservice](https://developer.amazon.com/en-US/docs/alexa/custom-skills/configure-web-service-self-signed-certificate.html)
  * Note that you cannot use self-signed certificates in production.
## In Skill Purchasing
* [Types of products](https://developer.amazon.com/en-US/docs/alexa/custom-skills/sell-products-in-an-alexa-skill.html)
* [Create product](https://developer.amazon.com/en-US/docs/alexa/in-skill-purchase/create-isp-dev-console.html)
## Skill Interfaces for Alexa enabled device (like Echo, Show)
* [AudioPlayer Interface](https://developer.amazon.com/en-US/docs/alexa/custom-skills/audioplayer-interface-reference.html)
* [Display Interface](https://developer.amazon.com/en-US/docs/alexa/custom-skills/display-interface-reference.html)
* [VideoApp Interface](https://developer.amazon.com/en-US/docs/alexa/custom-skills/videoapp-interface-reference.html)
> > How to enable the interface? what intents are available? what are required intents? If there are events supported, what are those?
## Understand Account Linking 
* [Concepts](https://developer.amazon.com/en-US/docs/alexa/account-linking/account-linking-concepts.html)
* [Implement authorization grant type - all skills](https://developer.amazon.com/en-US/docs/alexa/account-linking/configure-authorization-code-grant.html)
* [Implement implicit grant type - custom skills](https://developer.amazon.com/en-US/docs/alexa/account-linking/configure-implicit-grant.html). Key takeaway, implicit is only available for custom skills.
## Pre-built Skills
* [Different skill models](https://developer.amazon.com/en-US/docs/alexa/ask-overviews/understanding-the-different-types-of-skills.html) and [pre-built skill list and types](https://developer.amazon.com/en-US/docs/alexa/ask-overviews/list-of-skills.html)
## Publish Skill
* [Build and publish Alexa skill tutorial](https://developer.amazon.com/en-US/alexa/alexa-skills-kit/get-deeper/tutorials-code-samples/build-an-engaging-alexa-skill/module-8)
> > This is page 8 of tutorial, but you should do this whole tutorial as well.
## Skill Metrics
* [Skill Metrics](https://developer.amazon.com/en-US/docs/alexa/devconsole/measure-skill-usage.html)
* [Understand metrics](https://developer.amazon.com/en-US/docs/alexa/devconsole/interpret-metrics-results.html)
