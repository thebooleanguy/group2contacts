# Group2Contacts

Extract group participants and create contacts in Google Contacts.

This repository contains the initial project scaffold only. Application features
and Google account authorization have not been implemented.

## Requirements

- Java 17 or newer
- Apache Maven 3.9 or newer

## Build and test

Build the project:

```shell
mvn clean package
```

Run the test suite:

```shell
mvn test
```

## Project structure

```text
src/
└── main/
    └── java/
        └── com/group2contacts/
            └── Group2ContactsApplication.java
```

The Maven configuration includes Selenium 4 and the Google People API client
for future development.
