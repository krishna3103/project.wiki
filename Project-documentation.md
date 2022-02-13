# Objective
* Import XML data file from local or online, to google spreadsheet via google spreadsheet APIs.

# Key outcome
* Easy to set up the project via docker
* Install the dependencies like PHPUnit and google/apiclient via composer
* Use symphony command to execute: import XML data to google sheet
* Wrote Tests cases
* Error handling
* Log the error in file based on env(var/log/dev.log **OR** var/log/prod.log)
* Follow the SOLID principles
* Follow the PSR
* Git repo
* Project documentation

# Command documentation
**File Path:**
>src/Command/CoffeeFeedCommand.php

**Usage:**
* Execute below command from project folder
>`php bin/console app:coffee-feed <filePath> [<type>]`

**Arguments:**
* filePath: Provide the absolute XML file path. This param is required
* type: This may be 'online' or 'offline'. For accessing FTP files, the type must be 'online' for others 'offline'. This is optional by default is 'online'.

**Description:**
* This command push online or offline XML file data to google sheet.

**Output:**
>`[OK] Data uploaded to coffee-feed sheet completed. Total affected rows: 3450`

# Command Tests documentation
**File Path:**
>tests/CoffeeFeedCommandTest.php

**Usage:**
* Execute below command from project folder.
>`php ./vendor/bin/phpunit tests/CoffeeFeedCommandTest.php`

**Output:**
>`OK (1 test, 3 assertions)`






