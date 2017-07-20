## Edge Device

### Code transport layer
* Updates core code automatically as published from Central Compute Core Repo
* Maintains catalog of local skills and remotely available skills referenced by installed local skills
* Responsible for moving skill code onto local device on demand from loaded skills
* Responsible for publishing skill code to central repo if created on local device
* Updates Executive skill trigger network on demand from new skill publications from Central Compute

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

## Central Compute

### Core code repo
* Git repo of core Central and Edge codebase
* Publishes message to all Edge Computes when updates to codebase are available for download
* Signs all code updates with private key to resist tampering to deploys

### Skill repo
* Git repo of all skill codebases
* Signs all code updates with private key
* Distributes skill code on demand from Edge Computes
* Publishes updates of available skills and associated trigger networks to Edge Computes

### Identity manager
* Maintains record of each user of the AI (across all Edge Computes)
* Maintains two-factor authentication parameters for each user
* Provides authentication of user based on requests from Edge Computes
* Generates and maintains user encryption keys

### Long-term memory
* Multi-tenant storage of long-term memory data published from Edge Computes
* All data stored and transmitted encrypted with user's key
* Data stored in fault-tolerant, redundant, zero-administration storage (e.g. AWS Dynamo)

### Compute resources
* Executes skills on central processors on demand from Edge Compute skills (may be necessary to provide computation-intensive skills sufficient resources to be useful, e.g. 3D rendering or deep-learning network training)
* May leverage farming out of compute tasks to external compute resources (e.g. Watson, Tensor farms, Spark clusters, etc.)
* Provides gateway to external APIs not directly accessible from Edge Compute resources (e.g. due to single-device licensing requirements)


