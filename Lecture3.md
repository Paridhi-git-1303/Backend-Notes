# First Node Server
  DNS:- Domain Name System

  ## How DNS works?
    DNS Resolver --> Root DNS:- starting point for DNS resolution
                              :- directs queries for TLD
                        |
                        |
                       \ /

                      TLD:- specific TLD domains and directs them to authoritative DNS 
                        |
                        |
                       \ /

                      Authoritative:- contains actual IP address of domain

  ## How web works?
    1) Client request initiation
    2) DNS Resolution
    3) TCP Connection
    4) HTTP request
    5) Server Processing
    6) HTTP response 
    7) Network transmission
    8) Client receives response
    9) Rendering
# Node Core Modules 
    Built-in :- core modules included with node.js installation
    directly available for use
    highly optimized for performance
  ### List of modules 
    fs(file system):- file operations
    http:- creates http servers and requests
    https:- launch a ssl(Secure Socket Layer) server
    path:- handling and transforming file
    paths.os:- OS related utilities
    events:- event-driven programming
    crypto:- hashing and encryption
    url:- formats url strings

## Keywords
  ### Require keyword
    imports modules
    modules are cached after first require call
    .js is added automatically
    searches for modules in core, node_modules and file paths

    Syntax:- const moduleName = require('module');
    
