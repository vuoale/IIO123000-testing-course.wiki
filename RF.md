## Asennus

1. pip install robotframework
2. pip install robotframework-selenium2library
3. cd /usr/bin/
4. wget https://github.com/mozilla/geckodriver/releases/download/v0.11.1/geckodriver-v0.11.1-linux32.tar.gz
5. tar -xvzf geckodriver-v0.11.1-linux32.tar.gz
6. chmod +x geckodriver
7. sudo apt-get install xvfb
8. sudo apt-get install firefox xvfb

## Kissa scripti
~~~~
*** Settings ***
Library    Selenium2Library

*** Test Cases ***
Selaimen Testaus
    Open Browser    http://www.wikipedia.fi    firefox
Haetaan kissa
    Input Text      id=searchInput       kissa
    Click Button        id=searchButton
Tarkistetaan onko sivulla kissan kuva
    Wait Until Page Contains    kotikissa
    Page Should Contain Image   Collage of Six Cats-01.jpg
~~~~

## Jenkins scripti

~~~~
*** Settings ***
Library    Selenium2Library

*** Test Cases ***
Selaimen Testaus
    Open Browser        https://accounts.jenkins.io/login?from=%2Fmyself%2F    firefox
Kirjaudutaan sisään
    Input Text  id=userid       testitestaaja
    Input Password      name=password   asd
    Submit Form
Katsotaan ollaanko aloitussivulla
    Wait Until Page Contains    Your Profile
~~~~

Scriptien ajo komento: `xvfb-run robot testi.txt`