# Databases

## botr database

This needs a new user that replaces current _jwpl1_ user with identical access rights.

Used in:
 * botr.conf

Used on servers:
 * content servers
 * sys server
 * api servers

## stats database

This needs a new user that replaces current _jwpl1_ user with identical access rights.

Used in:
* botr.conf

Used on servers:
* sys server

## transcoding database

This needs a new user that replaces current _botr_ user with identical access rights.

Used in:
* transcoding.conf
* transam config

Used on servers:
* transcoding api
* upload servers
* transcoder servers
* transam

# S3 credentials

## Originals storage

Used in:
 * botr.conf
   * s3_access_key
   * s3_secret_key

Used on:
 * sys

## Conversions & small assets storage

Used in:
 * botr.conf
   * central_storage_access_key
   * central_storage_secret_key

Used on:
 * sys

# JWPlatform users with elevated credentials

## Accounts user by portal

* botr (sub)reseller account (?)
  * Used by: 
    * legacy jwplatform dashboard
* subadmin account (?)
  * Used by:
    * legacy jwplatform dashboard
* more?