# Versioning of data and code

[![DOI](https://zenodo.org/badge/github/317571075.svg)](https://doi.org/10.5281/zenodo.24918454)

This is a lesson versioning for data management. The lesson is divided into four episodes covering how to get started with version control using Git.

## Learning outcome

- I have locally worked with my code/documentation/data on a version controlled system
- (optional, i.e. for advanced/lucky learners) ... with a standard branching workflow

## To build this lesson

## Install dependencies
```
conda env update -n name-of-your-env -f environment.yml
conda activate name-of-your-env
gem install bundler
bundle install
```

## Build lesson
```
conda activate name-of-your-env
bundle exec jekyll build
```

## Preview lesson locally
```
$ conda activate name-of-your-env
$ bundle exec jekyll serve
```
