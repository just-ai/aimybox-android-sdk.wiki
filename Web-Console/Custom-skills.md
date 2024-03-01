# Custom voice skills

You are not limited with only voice skills built-in into [Aimybox web console](/Web-Console/Introduction-to-Aimybox-Web-console.md). Custom skills enable you to create your own voice features for your voice assistant.

# How to create custom skill

Click on **Create custom skill** button in your voice project created through [Aimybox web console](/Web-Console/Introduction-to-Aimybox-Web-console.md). Here you have to setup some settings of your voice skill.

* **Skill name** - an arbitrary skill's name
* **Skill samples** - a collection of natural language phrases that activate your skill
* **Custom parameters** - if your skill uses some dynamic data like passwords or API keys you can configure it here
* **Skill source** - configure the place where your skill's logic is hosted

### Custom skill source

Your custom skill could be hosted anywhere in the cloud. Now you can use

* [Aimylogic](/Web-Console/Aimylogic-webhook.md)
* [Dialogflow](/Web-Console/Dialogflow-agent.md)
* [Custom Payload](/Web-Console/Custom-Payload.md)

_Once the user speaks some phrase to the assistant, Aimybox recognises it and sends the recognised text to the Aimybox API. This phrase matches with sample phrases you've provided in your custom skills using the NLU algorithms. If any phrase matches to the skill successfully, Aimybox API picks this voice skill and it handles the user's query. Then all following user's queries go to this voice skill until the skill ends the session._
