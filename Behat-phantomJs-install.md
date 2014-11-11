First install phantomJs.

## Install phantomJs on local machine.
* (linux) 
```
sudo apt-get update
sudo apt-get install build-essential chrpath git-core libssl-dev libfontconfig1-dev libxft-dev
sudo apt-get install phantomjs
```

* (mac - with brew) 
```
brew update && brew install phantomjs
```

## Use phantomJs.
* Activate phantomJs from the terminal in a new tab (This should be kept running with the behat testing).
```
phantomjs --webdriver=8643
```

------------------------

Second, Install and run behat.

* We need to activate Behat.
cd to the behat directory.

* Copy the behat.yml example file
```
cp behat.local.yml.example behat.local.yml
```

* If you never activated behat before, you need download composer with the following commands:
```
curl http://getcomposer.org/installer | php
sudo apt-get install curl
```

* Add the following dependencies to your ``composer.json``
```json
{
  "require": {
    "drupal/drupal-extension": "v0.1.5",
    "behat/behat": "2.5.*@stable",
    "behat/mink": "1.5.*@stable",
    "behat/mink-extension": "*",
    "behat/mink-browserkit-driver": "*",
    "behat/mink-selenium2-driver": "*"
  },
  "config": {
    "bin-dir": "bin/"
  }
}
```

* Add phantomJs to your ``behat.yml``
```yml
phantomjs:
  context:
      class:  'FeatureContext'
  extensions:
    Behat\MinkExtension\Extension:
      goutte: ~
      selenium2:
        wd_host: "http://localhost:8643/wd/hub"
```

* Install the composer.phar
```
php composer.phar install
```

* Run behat with phantomJS with this command:
```
bin/behat -p phantomjs
```


If you get this error:
Drupal\Exception\BootstrapException]                                         
  Unable to determine Drupal core version. Supported versions are 6, 7, and 8.

Check the path of the drupal installation in your new behat.yml.local file.