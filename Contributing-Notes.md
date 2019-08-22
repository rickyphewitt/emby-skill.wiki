# Contributing Notes
A few notes to help those who want to contribute and a place to put various things I always forget when working on the skill

## Intent Testing/Mocking
To run a single skills intent test locally
* activate the mycroft venv from the mycroft repo - ``` . venv-activate.sh  ```
* cd into ``` {mycroft/repo}/test/integrationtests/skills```
* run ``` pytest skill_tester.py {location/ToEmby/Skill} ```
* Complete docs: https://github.com/MycroftAI/mycroft-skills/wiki/Writing-intent-tests-for-skills