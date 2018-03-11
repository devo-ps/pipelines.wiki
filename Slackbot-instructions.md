
__NOTE: The code for this feature is in `feature-slackbot` branch PR #84__

# Feature description

Pipelines can be triggered using Slack slash commands. The parameters in the command are passed to your pipelines as `vars`. All pipelines in your server share the same slackbot URL.

Currently, you have to restart pipelines server if you add new pipelines

Currently, there is no UI to expose the full slackbot URL that you have to configure in Slack. You can see the code from GET /triggers (using network explorer for example) or bychecking the `.pipeline-store.json` file.

The command arguments can be accessed in your pipeline definition either directly at root level like `{{ command }}` or under `webhook_content` like `{{ webhook_content.command }}`.

# Enabling slackbot for your pipelines

__Update your pipeline definition__

Add slackbot plugin to your pipeline you need to enable the plugin and configure the command you use and the arguments:
```yaml
vars:
  slackbot:
    command: 'deploy'
    arguments:
      - command
      - component
      - environment
      - version

plugins:
 - slackbot
```
Notes:
- Command: This is the first word in the slack message that will tell pipelines what pipeline to run. For example in case of `/pipelines-test deploy api` the `deploy` would be the command.
- Arguments: Positional arguments from the slack message are converted into named variables based on the `arguments` list.

__Get the slackbot code__

Open pipelines on the webhook tab and open network explorer in chrome. See the slackbot part of the GET /triggers call. Take a note of the UUID you see there, you need it in the next step. Note this code is same for all pipelines in the workspace.

__Configure slack__

Go to the slash commands section in your Slack admin UI: https://xyz.slack.com/apps/A0F82E8CA-slash-commands?page=1 (replace `xyz` with your org name). Or navigate through Configure Apps > Custom integrations > Slash commands. 

Steps:
- Click Add Configuration`
- Type in your command, we recommend structure like `/pipelines-(projectname)`. Click Add Slack Integration
- Find the URL field and fill in `http://(your pipelines host)/api/slackbot/(slackbot-code)` where slackbot-code is the code you found in the previous step. Example of a full URL: `http://12dae39b.ngrok.io/api/slackbot/d9dd879c-6925-16ef-afb7-1ffc610e2170`
- Find `Customize Name` and write `Pipelines`
- Find `Customize Icon` and download and upload ![](https://user-images.githubusercontent.com/919180/37255073-09a609d8-2582-11e8-828a-2f76c7d13297.jpg)
- Click "Save integration"
- Test it! Write something like `/pipelines-test deploy api master` that matches your configuration on any slack channel or private chat.