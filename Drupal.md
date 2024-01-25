# Drupal-Keycloak Integration

Drupal and Keycloak can be manually configured. After attempts to automate the process we decided that the best way forward would be a custom Drupal image, incorporating drush from the start and then using drush to automate installation of the OAuth2 module, configuring drupal. The move the configuration for the OAuth2 into the container.

## Setup

TBD