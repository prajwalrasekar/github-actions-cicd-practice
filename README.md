# github-actions-cicd-practice
name: My first ci pipeline
on:
push:
branches:
-main

jobs:
build:
runs-on: ubuntu-latest

steps:
-name: checkout code
uses: actions/checkout@v4

-name: print message
run: echo "ci pipeline started successfullt"
-name: check repo files
run: ls -la
