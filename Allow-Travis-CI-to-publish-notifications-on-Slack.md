# Purpose

Allow **Travis CI** to publish notifications for a Heliosphere repository on **Slack**.

# How-To

- Open a web browser and go to: [https://heliosphere-team.slack.com/apps](https://heliosphere-team.slack.com/apps)
- Select **Travis** as the application to integrate.
- Click the **Add Configuration** button.

Go and edit your **.travis.yml** file for the repository you want to do the integration and paste one of the following lines of code:

## 1. Simple Notifications:
    notifications:
       slack: heliosphere-team:<token>

## 2. Multi-channel Notifications:
    notifications:
      rooms:
      - heliosphere-team:<token>#general
      - heliosphere-team:<token>#random

## 3. Encrypting your credentials:
Run the following command in a terminal window:

    travis encrypt -r <owner>/<repo_name> "heliosphere-team:<token>" --add notifications.slack