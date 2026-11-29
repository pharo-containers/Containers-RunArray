# Containers-RunArray

[![CI](https://github.com/pharo-containers/Containers-RunArray/actions/workflows/CI.yml/badge.svg)](https://github.com/pharo-containers/Containers-RunArray/actions/workflows/CI.yml)
![Pharo](https://img.shields.io/badge/Pharo-13%20%7C%2014%20%7C%2015-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A runarray is a collection optimized for sequence of repeating values. 

## Loading 
The following script installs Containers-RunArray in Pharo.

```smalltalk
Metacello new
  baseline: 'ContainersRunArray';
  repository: 'github://pharo-containers/Containers-RunArray:v1.0.0/';
  load.
```

## If you want to depend on it 

Add the following code to your Metacello baseline or configuration 

```smalltalk
spec 
   baseline: 'ContainersRunArray' 
   with: [ spec repository: 'github://pharo-containers/Containers-RunArray:v1.0.0/' ].
```
