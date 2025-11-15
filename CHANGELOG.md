# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.0](https://github.com/EqualMa/const-itoa/compare/55ab2516e36e230c9110a5ecf067393092779053...v0.1.0) - 2025-11-16

### Features

- Const api with [`Format`](https://docs.rs/const-itoa/0.1.0/const_itoa/struct.Format.html).

### BREAKING CHANGES

- Package is renamed to `const-itoa`
- feature `no-panic` doesn't work anymore because `no_panic attribute on const fn is not supported`
- `rust-version = "1.83"`
