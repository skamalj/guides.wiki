This guide covers material for Alexa skill builder speciality certification.  This exam, unlike other, goes too deep into the subject, so you will need to understand all the details around build , test , deploy cycle for skills along with all details of request, response jsons , interfaces and 3rd party integrations. In the links below, wherever you see code examples, do them where feasible. For most part you can get away by just using your phone as a test device. I had access to Alexa Echo, which I used along with phone.
I did not go through publish process, I just went through it and let it fail to understand the process.

## Skill Development
* [Different Skill Models](https://developer.amazon.com/en-US/docs/alexa/ask-overviews/understanding-the-different-types-of-skills.html)
* [Skill Invocation](https://developer.amazon.com/en-US/docs/alexa/custom-skills/understanding-how-users-invoke-custom-skills.html)
* [Invocation Name Requirement](https://developer.amazon.com/en-US/docs/alexa/custom-skills/choose-the-invocation-name-for-a-custom-skill.html)
>>  * Can be changed anytime during development 
>>  * Cannot be changed once skill is published
* [Build Skill using Console](https://developer.amazon.com/en-US/docs/alexa/devconsole/create-a-skill-and-choose-the-interaction-model.html)
* * This above step walks you through build and test cycle for a skill. At this point just go through the process, most of the things may not make sense and that is fine.
* [Understand Alexa Hosted Skills](https://developer.amazon.com/en-US/docs/alexa/hosted-skills/build-a-skill-end-to-end-using-an-alexa-hosted-skill.html)
* Build Skill Using CLI [Overview](https://developer.amazon.com/en-US/docs/alexa/smapi/quick-start-alexa-skills-kit-command-line-interface.html) and [Create Skill using CLI](https://developer.amazon.com/en-US/docs/alexa/smapi/ask-cli-intro.html) 
* * I used CLI predominantly from this point*  onward. Using CLI gets you detailed access to all the code and build files, so one can understand what exactly goes behind the scenes. Developer console was used to view what all was being created in what section when CLI pushed the code.

## Custom Skill
* [Create Intents, Utterances and Slots](https://developer.amazon.com/en-US/docs/alexa/custom-skills/create-intents-utterances-and-slots.html)
* * At the bottom of above page, there is "json" example, use that to update the code that you generated in development section and see if you can get it to work. My code is here for [reference](https://github.com/skamalj/aws-alexa)
* [Custom Slot Types](https://developer.amazon.com/en-US/docs/alexa/custom-skills/create-and-edit-custom-slot-types.html)
* [Synonyms and IDs](https://developer.amazon.com/en-US/docs/alexa/custom-skills/define-synonyms-and-ids-for-slot-type-values-entity-resolution.html)
* [Collect Multiple Values](https://developer.amazon.com/en-US/docs/alexa/custom-skills/collect-multiple-values-in-a-slot.html)
* ### My Notes on Custom and Extended Slots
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
`
## Skill Interfaces
## Pre-built Skills
