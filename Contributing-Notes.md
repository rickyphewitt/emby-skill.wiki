# Contributing Notes
A few notes to help those who want to contribute and a place to put various things I always forget when working on the skill

## Intent Testing/Mocking
* Mock new server calls in the repo/test/__init__.py file
To run all tests
* activate the mycroft venv from the mycroft repo - ``` . venv-activate.sh  ```
* cd into ``` {mycroft/repo}/test/integrationtests/skills```
* run ``` pytest discover_tests.py {location/ToEmby/Skill} ```
* Complete docs: https://github.com/MycroftAI/mycroft-skills/wiki/Writing-intent-tests-for-skills

## Updating The version of Skill in the Mycroft Skills repo
* clone https://github.com/MycroftAI/mycroft-skills
** Set above repo remote to a forked version of repo so you can push a branch to it
* init submodules ```git submodule init  && git submodule update```
* cd into skill repo ``` cd emby/ ```
* checkout/pull master (or desired branch) ```git checkout mastter && git pull ```
* cd back up to skills repo ``` cd ../ ```
* add submodule ``` git add emby ```
* commit or ammend existing commit
* push to forked repo/branch ``` git push origin localbranchname ```

## MyCroft Logging Levels
* 20 == info
* 30 == warning
* 40 == critical
* 50 == error
* Example: ``` self.log.log(20, "info level log") ```
