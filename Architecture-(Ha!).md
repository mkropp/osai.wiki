## Edge Device

### Skill transport layer
* Maintains catalog of local skills and remotely available skills referenced by installed local skills
* Responsible for moving skill code onto local device on demand from loaded skills
* Responsible for publishing skill code to central repo if created on local device

### Speech engine
* Processes spoken input and transforms to text that is available to process by local skills
* Converts output text to speech for feedback to user
* Recognizes user voice, tone, cadence to enable authentication

### The Executive
* Maintains core Motivation(s) to set appropriate context for all input/output interactions
* Maintains current conversational context to allow continuity of interactions during a conversation
* Maintains prior interaction context to allow continuation of interactions across conversations 
* Determines appropriate skill(s) to employ in current conversational context
* Bootstraps skills to employ at set intervals or in response to environmental stimuli
* Determines which data resulting from skills execution should be committed to long-term memory

### Local working memory
* Maintains required working data for the executive and currently in-process skills
* Erases local storage upon completion of skills execution

### Long-term memory manager
* Connects with central storage to retrieve catalog of long-term memory data available
* Retrieves long-term memories on demand from skills
* Stores long-term memories at command of Executive

### Persona
* Adds application-specific context to be employed by the Executive for this particular device or use case
* Knows its name, physical attributes, location, purpose, serial number

